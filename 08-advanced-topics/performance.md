# Performance Optimization

This guide covers performance optimization techniques for RimWorld mods, including profiling tools, caching strategies, allocation reduction, and efficient API usage patterns.

## Profiling Tools

### Dub's Performance Analyzer

[Dub's Performance Analyzer](https://github.com/simplyWiri/Dubs-Performance-Analyzer) is the primary profiling tool for RimWorld mods. It injects minimal-overhead timing code via IL transpilation to measure method execution times without significantly impacting performance.

**Key categories:**

| Category | Description | Update Rate |
|---|---|---|
| Tick | Game logic updates | Varies with speed (1x=60 tps, 3x=360 tps) |
| Update | Per-frame logic | Constant ~60 fps |
| GUI | UI rendering | Constant ~60 fps |

An average of ~2ms in the Tick category at 3x speed is worse than ~3ms in any other category, because tick methods are called far more frequently at higher speeds.

**Profiling approaches:**

- **Individual method** -- target a specific method for timing
- **Type-wide** -- profile all methods within a class
- **Harmony patch analysis** -- measure overhead of patches
- **Assembly/mod-wide** -- profile everything a mod does
- **Internal method profiling** -- drill into sub-calls of a method

**Visual indicators:**

- Red: method consuming over 75% of category time
- Blue: 25-75% of category time
- Grey: under 25% of category time

**For mod developers:** create an `Analyzer.xml` configuration file to pre-define profiling targets for streamlined development.

### Unity Profiler

Unity's built-in profiler can be attached to RimWorld for lower-level analysis. This requires debug player builds (see the [Debugging](./debugging.md) guide) and provides memory allocation tracking, GPU profiling, and frame-by-frame analysis that Dub's Analyzer does not cover.

### dotPeek Performance Profiling

JetBrains dotPeek can be attached for performance profiling to identify bottlenecks at the .NET level, complementing Dub's game-specific analysis.

## Tick Rate Considerations

### Not Every Tick Needs Processing

The most common performance mistake in RimWorld modding is doing work every single tick. At 3x speed, your `Tick()` method runs 360 times per second.

```csharp
// BAD: runs every single tick
public override void Tick()
{
    base.Tick();
    ExpensiveCalculation(); // 360 calls/second at 3x speed
}

// GOOD: run every N ticks using modulo
public override void Tick()
{
    base.Tick();
    if (Find.TickManager.TicksGame % 250 == 0) // ~every 4 seconds
    {
        ExpensiveCalculation();
    }
}
```

### Standard Tick Intervals

RimWorld uses these conventions for tick intervals:

| Interval | Ticks | Approx. Real Time (1x) | Use Case |
|---|---|---|---|
| Rare | 250 | ~4.2 seconds | Non-urgent checks |
| Long | 2000 | ~33.3 seconds | Periodic updates |
| Very Rare | Custom | Minutes+ | Background maintenance |

```csharp
// Use TickRare() and TickLong() overrides when available
public override void TickRare()
{
    // Called every 250 ticks -- preferred for most periodic work
    UpdateState();
}

public override void TickLong()
{
    // Called every 2000 ticks -- for infrequent maintenance
    CleanupOldData();
}
```

### Stagger Tick Offsets

When many objects tick simultaneously, they all compete for the same frame. Use `thingIDNumber` to stagger:

```csharp
public override void Tick()
{
    base.Tick();
    // Stagger by thingIDNumber so not all instances tick on the same frame
    if ((Find.TickManager.TicksGame + thingIDNumber.GetHashCode()) % 250 == 0)
    {
        DoPeriodicWork();
    }
}
```

### RimWorld 1.6 Variable Tick Rates

RimWorld 1.6 introduced variable tick rates where pawns out of camera view update less frequently for non-time-sensitive systems (needs, health, mental states). Keep this in mind: your mod's per-pawn work should respect these patterns and not force full-rate ticking for off-screen pawns.

## Caching Strategies

### Stat Caching

RimWorld recalculates stat values every time they are requested. Cache expensive stat lookups:

```csharp
// BAD: recalculates every call
public float GetDamageMultiplier(Pawn pawn)
{
    return pawn.GetStatValue(StatDefOf.MeleeDamageFactor); // expensive every time
}

// GOOD: cache with expiry
private Dictionary<Pawn, (float value, int expireTick)> _statCache = new();

public float GetDamageMultiplier(Pawn pawn)
{
    int currentTick = Find.TickManager.TicksGame;
    if (_statCache.TryGetValue(pawn, out var cached) && currentTick < cached.expireTick)
    {
        return cached.value;
    }

    float value = pawn.GetStatValue(StatDefOf.MeleeDamageFactor);
    _statCache[pawn] = (value, currentTick + 300); // cache for 5 seconds
    return value;
}
```

### Def Lookups

`DefDatabase<T>.GetNamed()` is O(n) in some implementations. Cache Def references in static fields:

```csharp
// BAD: looking up defs repeatedly
public void ApplyEffect(Pawn pawn)
{
    var hediff = DefDatabase<HediffDef>.GetNamed("MyMod_CustomHediff");
    pawn.health.AddHediff(hediff);
}

// GOOD: cache def reference at startup
[DefOf]
public static class MyDefOf
{
    public static HediffDef MyMod_CustomHediff;
}

// Or use static fields with lazy initialization
private static HediffDef _cachedDef;
private static HediffDef CachedDef =>
    _cachedDef ??= DefDatabase<HediffDef>.GetNamed("MyMod_CustomHediff");
```

### Result Caching with Dirty Flags

For values that change infrequently, use a dirty flag pattern:

```csharp
private bool _isDirty = true;
private List<Pawn> _cachedPawns;

public List<Pawn> GetEligiblePawns()
{
    if (_isDirty)
    {
        _cachedPawns = Find.CurrentMap.mapPawns.FreeColonists
            .Where(p => p.health.capacities.CanBeAwake)
            .ToList();
        _isDirty = false;
    }
    return _cachedPawns;
}

// Mark dirty when something changes
public void OnPawnStateChanged() => _isDirty = true;
```

## Reducing GC Pressure

### Avoid Allocations in Tick Methods

The garbage collector causes frame hitches. Every allocation in a tick method contributes to GC pressure:

```csharp
// BAD: allocates a new list, new strings, new lambda every tick
public override void Tick()
{
    var nearbyPawns = map.mapPawns.AllPawnsSpawned
        .Where(p => p.Position.DistanceTo(this.Position) < 10f)
        .ToList(); // new List allocation every tick
    
    string label = $"Found {nearbyPawns.Count} pawns"; // new string allocation
}

// GOOD: reuse collections, avoid allocations
private readonly List<Pawn> _nearbyPawnsBuffer = new();

public override void Tick()
{
    if (Find.TickManager.TicksGame % 60 != 0) return;

    _nearbyPawnsBuffer.Clear();
    foreach (var pawn in map.mapPawns.AllPawnsSpawned)
    {
        if (pawn.Position.InHorDistOf(this.Position, 10f))
        {
            _nearbyPawnsBuffer.Add(pawn);
        }
    }
}
```

### Object Pooling

For frequently created and destroyed objects, use pooling:

```csharp
public static class ListPool<T>
{
    private static readonly Stack<List<T>> Pool = new();

    public static List<T> Get()
    {
        return Pool.Count > 0 ? Pool.Pop() : new List<T>();
    }

    public static void Return(List<T> list)
    {
        list.Clear();
        Pool.Push(list);
    }
}

// Usage
public void ProcessThings()
{
    var tempList = ListPool<Thing>.Get();
    try
    {
        // populate and use tempList
        foreach (var thing in map.listerThings.AllThings)
        {
            if (thing.def.category == ThingCategory.Item)
                tempList.Add(thing);
        }
        ProcessItems(tempList);
    }
    finally
    {
        ListPool<Thing>.Return(tempList);
    }
}
```

RimWorld internally uses `SimplePool<T>` for similar purposes. Check if the pool type you need already exists in the `Verse` namespace.

### StringBuilder Reuse

```csharp
// BAD: new StringBuilder each call
public string BuildDescription()
{
    var sb = new StringBuilder();
    // ... build string ...
    return sb.ToString();
}

// GOOD: reuse a single StringBuilder
private static readonly StringBuilder DescriptionBuilder = new();

public string BuildDescription()
{
    DescriptionBuilder.Clear();
    // ... build string ...
    return DescriptionBuilder.ToString();
}
```

### Avoid LINQ in Hot Paths

LINQ allocates enumerator objects and delegate closures:

```csharp
// BAD: LINQ in a frequently called method
var target = pawns.FirstOrDefault(p => p.Faction == Faction.OfPlayer);
int count = things.Count(t => t.def == ThingDefOf.Steel);
var sorted = items.OrderBy(i => i.MarketValue).ToList();

// GOOD: manual iteration
Pawn target = null;
foreach (var p in pawns)
{
    if (p.Faction == Faction.OfPlayer) { target = p; break; }
}

int count = 0;
foreach (var t in things)
{
    if (t.def == ThingDefOf.Steel) count++;
}
```

## HashSet vs List Performance

### When to Use HashSet

`Contains()` performance is the critical difference:

| Operation | List<T> | HashSet<T> |
|---|---|---|
| Contains() | O(n) | O(1) |
| Add() | O(1) amortized | O(1) amortized |
| Remove() | O(n) | O(1) |
| Iteration | O(n) | O(n) |
| Memory | Lower | Higher |

```csharp
// BAD: checking membership in a List
private List<ThingDef> _allowedDefs = new();

public bool IsAllowed(ThingDef def)
{
    return _allowedDefs.Contains(def); // O(n) scan every call
}

// GOOD: use HashSet for membership checks
private HashSet<ThingDef> _allowedDefs = new();

public bool IsAllowed(ThingDef def)
{
    return _allowedDefs.Contains(def); // O(1) hash lookup
}
```

### Practical Threshold

For very small collections (fewer than ~10 items), `List.Contains()` can be faster than `HashSet.Contains()` due to cache locality and hash computation overhead. For anything larger, prefer `HashSet`.

## ListerThings and Efficient Thing Queries

### Use ListerThings Instead of Manual Iteration

`ListerThings` maintains pre-sorted lists of things by category and def. Always prefer it over iterating all things:

```csharp
// BAD: iterating all things and filtering
foreach (var thing in map.spawnedThings)
{
    if (thing.def == ThingDefOf.Steel)
    {
        // process steel
    }
}

// GOOD: use listerThings for indexed lookup
var steelThings = map.listerThings.ThingsOfDef(ThingDefOf.Steel);
foreach (var thing in steelThings)
{
    // process steel -- no filtering overhead
}
```

### Available Query Methods

```csharp
// By specific def
List<Thing> things = map.listerThings.ThingsOfDef(thingDef);

// By ThingRequest (more flexible)
List<Thing> things = map.listerThings.ThingsMatching(ThingRequest.ForDef(thingDef));
List<Thing> things = map.listerThings.ThingsMatching(ThingRequest.ForGroup(ThingRequestGroup.HaulableEver));

// By category
List<Thing> buildings = map.listerBuildings.allBuildingsColonist;
List<Building> beds = map.listerBuildings.AllBuildingsColonistOfClass<Building_Bed>();

// Region-based (for spatial queries)
List<Thing> nearby = region.listerThings.ThingsMatching(request);
```

### Finding Buildings for Recipes

```csharp
// Find all buildings that can perform a recipe
var workbenches = recipe.AllRecipeUsers
    .Where(thingDef => thingDef.IsBuildingArtificial)
    .SelectMany(thingDef => map.listerThings.ThingsOfDef(thingDef));
```

### Finding ThingComps

There is no built-in method to find all Things with a specific `ThingComp`. You must enumerate candidates and filter:

```csharp
// Find all things with a specific comp
var thingsWithComp = map.listerThings.ThingsMatching(ThingRequest.ForGroup(ThingRequestGroup.HasGUIOverlay))
    .Where(t => t.TryGetComp<CompMyCustom>() != null);
```

## GenClosest and Distance Calculations

### Using GenClosest

`GenClosest` provides optimized closest-thing searches:

```csharp
// Find closest thing of a def
Thing closest = GenClosest.ClosestThingReachable(
    root: pawn.Position,
    map: pawn.Map,
    thingReq: ThingRequest.ForDef(ThingDefOf.MealSurvivalPack),
    peMode: PathEndMode.ClosestTouch,
    traverseParams: TraverseParms.For(pawn),
    maxDistance: 100f
);

// Find closest from a custom set
Thing closest = GenClosest.ClosestThing_Global(
    center: pawn.Position,
    searchSet: candidateThings,
    maxDistance: 50f,
    validator: t => t.Spawned && !t.IsForbidden(pawn)
);
```

### Distance Calculation Performance

```csharp
// BAD: uses expensive square root
float dist = (posA - posB).LengthHorizontal;
if (dist < 10f) { ... }

// GOOD: compare squared distances (avoids square root)
float distSq = (posA - posB).LengthHorizontalSquared;
if (distSq < 100f) { ... } // 10f * 10f = 100f

// GOOD: use built-in helper
if (posA.InHorDistOf(posB, 10f)) { ... }
```

## Map Cell Iteration Patterns

### Avoid Full-Map Scans

Iterating all cells on a 250x250 map means processing 62,500 cells. Use spatial partitioning:

```csharp
// BAD: iterate entire map
foreach (IntVec3 cell in map.AllCells)
{
    if (cell.InHorDistOf(center, radius))
    {
        ProcessCell(cell);
    }
}

// GOOD: iterate only the bounding area
CellRect boundingRect = CellRect.CenteredOn(center, Mathf.CeilToInt(radius));
boundingRect = boundingRect.ClipInsideMap(map);
foreach (IntVec3 cell in boundingRect)
{
    if (cell.InHorDistOf(center, radius))
    {
        ProcessCell(cell);
    }
}
```

### Region-Based Iteration

Regions are RimWorld's spatial partitioning system. Use them for area-based queries:

```csharp
// Iterate things in nearby regions
RegionTraverser.BreadthFirstTraverse(
    root: pawn.GetRegion(),
    entryCondition: (from, to) => to.door == null || to.door.FreePassage,
    regionProcessor: region =>
    {
        foreach (var thing in region.listerThings.ThingsOfDef(targetDef))
        {
            // process thing
        }
        return false; // continue traversal
    },
    maxRegions: 25
);
```

## Texture and Material Caching

### Use MaterialPool

Never create `Material` objects in rendering code. Use `MaterialPool`:

```csharp
// BAD: new material every draw call
public override void Draw()
{
    var mat = new Material(ShaderDatabase.Transparent);
    mat.mainTexture = myTexture;
    // draws with new material -- leaks memory
}

// GOOD: use MaterialPool
public override void Draw()
{
    var mat = MaterialPool.MatFrom(texturePath, ShaderDatabase.Transparent);
    // MaterialPool caches and reuses materials
}
```

### Cache Texture Lookups

`ContentFinder<Texture2D>.Get()` is expensive with many mods loaded. Cache the result:

```csharp
// BAD: looks up texture every frame
public override void DrawGUIOverlay()
{
    var tex = ContentFinder<Texture2D>.Get("UI/MyIcon"); // expensive scan
    GUI.DrawTexture(rect, tex);
}

// GOOD: cache at class level
private static Texture2D _cachedIcon;
private static Texture2D CachedIcon =>
    _cachedIcon ??= ContentFinder<Texture2D>.Get("UI/MyIcon");

public override void DrawGUIOverlay()
{
    GUI.DrawTexture(rect, CachedIcon);
}
```

### Graphic Caching

Use `GraphicDatabase` for graphic objects:

```csharp
// Cache graphics in StaticConstructorOnStartup
[StaticConstructorOnStartup]
public static class MyGraphics
{
    public static readonly Graphic MyOverlay = GraphicDatabase.Get<Graphic_Single>(
        "Things/MyOverlay",
        ShaderDatabase.MetaOverlay,
        Vector2.one,
        Color.white
    );
}
```

## Lazy Evaluation Patterns

### Lazy<T> for Expensive Initialization

```csharp
public class MyModComponent
{
    // Only computed when first accessed
    private readonly Lazy<Dictionary<ThingDef, float>> _valueTable = new(() =>
    {
        var dict = new Dictionary<ThingDef, float>();
        foreach (var def in DefDatabase<ThingDef>.AllDefs)
        {
            dict[def] = ComputeExpensiveValue(def);
        }
        return dict;
    });

    public float GetValue(ThingDef def) => _valueTable.Value[def];
}
```

### Lazy Properties with Invalidation

```csharp
private List<Pawn> _cachedColonists;
private int _cachedColonistsTick = -1;

public List<Pawn> ActiveColonists
{
    get
    {
        int tick = Find.TickManager.TicksGame;
        if (_cachedColonistsTick != tick)
        {
            _cachedColonists = map.mapPawns.FreeColonists
                .Where(p => !p.Downed && !p.InMentalState)
                .ToList();
            _cachedColonistsTick = tick;
        }
        return _cachedColonists;
    }
}
```

## WorkGiver Performance

WorkGivers are a common source of performance problems. They scan the map for available jobs and are called frequently:

```csharp
public class WorkGiver_MyJob : WorkGiver_Scanner
{
    // BAD: scanning all things on the map
    public override IEnumerable<Thing> PotentialWorkThingsGlobal(Pawn pawn)
    {
        return pawn.Map.spawnedThings
            .Where(t => t.def == MyThingDef && SomeExpensiveCheck(t));
    }

    // GOOD: use listerThings and defer expensive checks
    public override IEnumerable<Thing> PotentialWorkThingsGlobal(Pawn pawn)
    {
        return pawn.Map.listerThings.ThingsOfDef(MyThingDef);
    }

    // Move expensive checks to HasJobOnThing, which is called per-candidate
    public override bool HasJobOnThing(Pawn pawn, Thing t, bool forced = false)
    {
        return SomeExpensiveCheck(t) && pawn.CanReserve(t);
    }
}
```

## Summary of Best Practices

1. **Profile first** -- use Dub's Performance Analyzer before optimizing
2. **Reduce tick frequency** -- use `TickRare()`, `TickLong()`, or modulo checks
3. **Stagger updates** -- offset tick checks with `thingIDNumber` to distribute load
4. **Cache expensive results** -- stat values, def lookups, spatial queries
5. **Use ListerThings** -- never iterate all spawned things when a filtered query exists
6. **Avoid LINQ in hot paths** -- manual loops avoid closure and enumerator allocations
7. **Use HashSet for membership** -- O(1) vs O(n) for `Contains()` checks
8. **Compare squared distances** -- avoid square root with `LengthHorizontalSquared`
9. **Pool temporary collections** -- reuse `List<T>` objects instead of allocating new ones
10. **Cache textures and materials** -- use `MaterialPool`, cache `ContentFinder` results
11. **Use regions** -- leverage RimWorld's spatial partitioning for area queries
12. **Avoid full-map iteration** -- use `CellRect` bounding boxes and region traversal
