# Incident System

The incident system is RimWorld's primary mechanism for generating gameplay events -- raids, resource drops, wanderer joins, disease outbreaks, and more. Every event the storyteller fires is ultimately an **incident** defined by an `IncidentDef` and executed by an `IncidentWorker`.

## IncidentDef

`IncidentDef` extends `Def` and contains all the configuration data for a single incident type. It is declared in XML and loaded into the `DefDatabase<IncidentDef>` at startup.

### Key Fields

| Field | Type | Description |
|---|---|---|
| `workerClass` | `Type` | The C# class (must extend `IncidentWorker`) that executes this incident |
| `category` | `IncidentCategoryDef` | The category this incident belongs to (e.g., `ThreatBig`, `Misc`) |
| `targetTags` | `List<IncidentTargetTagDef>` | Which target types this incident can fire on |
| `baseChance` | `float` | Base selection weight when the storyteller picks incidents |
| `earliestDay` | `int` | Minimum colony age in days before this incident can fire |
| `minPopulation` | `int` | Minimum colonist count required |
| `minRefireDays` | `float` | Cooldown in days before this incident can fire again |
| `minDifficulty` | `float` | Minimum difficulty setting required |
| `pointsScaleable` | `bool` | Whether threat points are used to scale this incident |
| `minThreatPoints` | `float` | Minimum threat points required to fire |
| `populationEffect` | `PopulationEffect` | How this incident affects population intent (None, Increase, Decrease) |
| `letterLabel` | `string` | Default label for the notification letter |
| `letterText` | `string` | Default body text for the notification letter |
| `letterDef` | `LetterDef` | The type of letter to display (e.g., `ThreatBig`, `PositiveEvent`) |
| `tale` | `TaleDef` | Tale recorded when the incident fires |
| `gameCondition` | `GameConditionDef` | Game condition started by this incident (e.g., Eclipse, ToxicFallout) |
| `durationDays` | `FloatRange` | Duration range for the associated game condition |
| `allowedBiomes` | `List<BiomeDef>` | Restricts incident to specific biomes (null = all biomes) |
| `chanceFactorByPopulationCurve` | `SimpleCurve` | Multiplier on base chance based on current population |
| `tags` | `List<IncidentTagDef>` | Tags for categorization and refire checking |
| `refireCheckTags` | `List<IncidentTagDef>` | If set, cooldown applies to all incidents sharing these tags |
| `pawnKind` | `PawnKindDef` | Pawn type to generate (for pawn-spawning incidents) |
| `pawnFixedGender` | `Gender` | Force generated pawn to a specific gender |
| `pawnMustBeCapableOfViolence` | `bool` | Whether the generated pawn must be capable of violence |

### Key Properties

- **`Worker`**: Lazily instantiates and caches the `IncidentWorker` defined by `workerClass`.
- **`NeedsParmsPoints`**: Queries the `category` to determine if this incident requires threat points.
- **`RefireCheckIncidents`**: Returns all incidents that share `refireCheckTags` with this incident (used for cooldown grouping).

### XML Example: Simple Incident

```xml
<IncidentDef>
  <defName>WandererJoin</defName>
  <label>wanderer joins</label>
  <category>Misc</category>
  <targetTags>
    <li>Map_PlayerHome</li>
  </targetTags>
  <workerClass>RimWorld.IncidentWorker_WandererJoin</workerClass>
  <baseChance>2.0</baseChance>
  <earliestDay>12</earliestDay>
  <minPopulation>0</minPopulation>
  <populationEffect>Increase</populationEffect>
  <letterLabel>Wanderer joins</letterLabel>
  <letterText>{PAWN_nameFull} has decided to join your colony.\n\n{PAWN_descriptionDetailed}</letterText>
  <letterDef>PositiveEvent</letterDef>
  <tale>WandererJoined</tale>
</IncidentDef>
```

### XML Example: Raid Incident

```xml
<IncidentDef>
  <defName>RaidEnemy</defName>
  <label>enemy raid</label>
  <category>ThreatBig</category>
  <targetTags>
    <li>Map_PlayerHome</li>
  </targetTags>
  <workerClass>RimWorld.IncidentWorker_RaidEnemy</workerClass>
  <baseChance>6.2</baseChance>
  <pointsScaleable>true</pointsScaleable>
  <minThreatPoints>35</minThreatPoints>
  <minRefireDays>3.8</minRefireDays>
  <earliestDay>6</earliestDay>
  <populationEffect>Increase</populationEffect>
</IncidentDef>
```

### XML Example: Game Condition Incident

```xml
<IncidentDef>
  <defName>Eclipse</defName>
  <label>eclipse</label>
  <category>Misc</category>
  <targetTags>
    <li>Map_PlayerHome</li>
  </targetTags>
  <workerClass>RimWorld.IncidentWorker_MakeGameCondition</workerClass>
  <baseChance>2.0</baseChance>
  <gameCondition>Eclipse</gameCondition>
  <durationDays>0.5~1.0</durationDays>
  <letterLabel>Eclipse</letterLabel>
  <letterText>An eclipse is shadowing the surface.</letterText>
  <letterDef>NeutralEvent</letterDef>
</IncidentDef>
```

---

## IncidentCategoryDef

Incident categories classify incidents into groups that the storyteller uses to select and balance events. `IncidentCategoryDef` is defined in XML and referenced by both `IncidentDef` and `StorytellerComp`.

### Built-in Categories

| Category | Description |
|---|---|
| `ThreatBig` | Major threats: raids, infestations, mech clusters, sieges |
| `ThreatSmall` | Minor threats: animal insanity, manhunters, single raider |
| `Misc` | General events: wanderer joins, cargo pods, eclipses, resource drops |
| `Disease` | Disease events: plague, flu, infections targeting humans or animals |
| `ShipChunkDrop` | Ship chunk impacts |
| `OrbitalVisitor` | Orbital traders |
| `AllyArrival` | Friendly caravans, visitors |
| `AllyAssistance` | Friendly faction military aid |
| `GiveQuest` | Quest-granting incidents |
| `FactionArrival` | Faction arrival events |
| `EndGame_ShipEscape` | Endgame ship-related events |

### Category Properties

Each `IncidentCategoryDef` declares whether incidents in the category require threat points via `needsParmsPoints`. `ThreatBig`, `ThreatSmall`, and `Disease` categories typically require points.

---

## IncidentWorker

`IncidentWorker` is the base class for all incident execution logic. It provides the framework for checking whether an incident can fire and executing it.

### Class Structure

```csharp
public class IncidentWorker
{
    public IncidentDef def;

    // Validates whether this incident can fire given current conditions
    public bool CanFireNow(IncidentParms parms, bool forced = false)
    {
        // Checks (all must pass):
        // 1. Target is compatible with def.targetTags
        // 2. Enough game days have passed (def.earliestDay)
        // 3. Difficulty is high enough (def.minDifficulty)
        // 4. Biome is allowed (def.allowedBiomes)
        // 5. Scenario allows it
        // 6. Population meets minimum (def.minPopulation)
        // 7. Cooldown has elapsed (def.minRefireDays / refireCheckTags)
        // 8. CanFireNowSub(parms) returns true
    }

    // Override this for custom pre-fire validation
    protected virtual bool CanFireNowSub(IncidentParms parms)
    {
        return true;
    }

    // Called by the storyteller to attempt execution
    public bool TryExecute(IncidentParms parms)
    {
        // Calls TryExecuteWorker(parms)
        // Records tale if def.tale is set
        // Returns success/failure
    }

    // Override this to implement incident behavior
    protected virtual bool TryExecuteWorker(IncidentParms parms)
    {
        Log.Error("Unimplemented TryExecuteWorker");
        return false;
    }

    // Helper to send notification letters
    protected void SendStandardLetter(
        LookTargets lookTargets,
        Faction relatedFaction = null,
        params string[] textArgs)
    {
        // Uses def.letterLabel, def.letterText, def.letterDef
    }

    public virtual float AdjustedChance => def.baseChance;
}
```

### Execution Flow

```
Storyteller calls TryFire(FiringIncident)
  -> CanFireNow(parms) validates conditions
  -> TryExecute(parms)
      -> TryExecuteWorker(parms)   [your custom logic]
      -> Record tale if applicable
```

### Custom IncidentWorker Example

A simple custom incident that spawns a meteorite:

```csharp
using RimWorld;
using Verse;

namespace MyMod
{
    public class IncidentWorker_CustomMeteor : IncidentWorker
    {
        protected override bool CanFireNowSub(IncidentParms parms)
        {
            Map map = (Map)parms.target;
            // Ensure we can find a valid drop cell
            return CellFinderLoose.TryFindSkyfallerCell(
                ThingDefOf.MeteoriteIncoming, map, out _);
        }

        protected override bool TryExecuteWorker(IncidentParms parms)
        {
            Map map = (Map)parms.target;

            if (!CellFinderLoose.TryFindSkyfallerCell(
                ThingDefOf.MeteoriteIncoming, map, out IntVec3 cell))
            {
                return false;
            }

            // Create the meteorite
            Building meteorite = (Building)ThingMaker.MakeThing(
                ThingDefOf.Meteorite);

            // Spawn as skyfaller
            SkyfallerMaker.SpawnSkyfaller(
                ThingDefOf.MeteoriteIncoming, meteorite, map, cell);

            // Send notification
            SendStandardLetter(
                new TargetInfo(cell, map),
                null);

            return true;
        }
    }
}
```

Paired with XML:

```xml
<IncidentDef>
  <defName>MyMod_CustomMeteor</defName>
  <label>custom meteorite impact</label>
  <category>Misc</category>
  <targetTags>
    <li>Map_PlayerHome</li>
  </targetTags>
  <workerClass>MyMod.IncidentWorker_CustomMeteor</workerClass>
  <baseChance>1.5</baseChance>
  <letterLabel>Meteorite!</letterLabel>
  <letterText>A meteorite has crashed near the colony.</letterText>
  <letterDef>NeutralEvent</letterDef>
</IncidentDef>
```

---

## IncidentParms

`IncidentParms` is a data container (`IExposable`) that carries runtime parameters when an incident fires.

### Fields

| Field | Type | Default | Description |
|---|---|---|---|
| `target` | `IIncidentTarget` | - | The map, world, or caravan being targeted |
| `points` | `float` | -1 | Threat points budget for scaling difficulty |
| `faction` | `Faction` | null | The faction involved (e.g., raiding faction) |
| `forced` | `bool` | false | If true, bypasses some CanFireNow checks |
| `spawnCenter` | `IntVec3` | Invalid | Spawn location on the map |
| `spawnRotation` | `Rot4` | South | Direction for spawned pawns/things |
| `generateFightersOnly` | `bool` | false | Only generate combat-capable pawns |
| `raidStrategy` | `RaidStrategyDef` | null | Tactical strategy for raids (Immediate, Siege, etc.) |
| `raidArrivalMode` | `PawnsArrivalModeDef` | null | How raiders arrive (EdgeWalk, CenterDrop, etc.) |
| `raidForceOneIncap` | `bool` | false | Force at least one raider to be incapacitated |
| `raidNeverFleeIndividual` | `bool` | false | Prevent individual raiders from fleeing |
| `traderKind` | `TraderKindDef` | null | Type of trader for trade caravans |
| `podOpenDelay` | `int` | 140 | Ticks before drop pods open |
| `pawnGroupMakerSeed` | `int?` | null | Seed for deterministic pawn group generation |
| `pawnGroups` | `Dictionary<Pawn, int>` | null | Pre-built pawn-to-group mapping |

---

## Incident Target Types

Incidents can target different things depending on their `targetTags`.

### IIncidentTarget Implementations

| Target Type | Tag DefName | Description |
|---|---|---|
| `Map` (player home) | `Map_PlayerHome` | The player's settled colony map |
| `Map` (temp) | `Map_Misc` | Temporary maps (quest sites, encounter maps) |
| `World` | `World` | World-level events (not tied to a specific map) |
| `Caravan` | `Caravan` | Events targeting a traveling caravan |

### Target Tag Usage in XML

```xml
<targetTags>
  <li>Map_PlayerHome</li>
</targetTags>
```

An incident can support multiple target tags:

```xml
<targetTags>
  <li>Map_PlayerHome</li>
  <li>Map_Misc</li>
</targetTags>
```

---

## IncidentQueue

The `IncidentQueue` manages incidents that are scheduled for future execution rather than firing immediately.

### Class Structure

```csharp
public class IncidentQueue : IExposable
{
    // Add an incident to fire at a specific tick
    public void Add(IncidentDef def, int fireTick,
                    IncidentParms parms, int retryDurationTicks = 0);
    public void Add(QueuedIncident qi);

    // Called every tick by Storyteller
    // Fires incidents when their scheduled tick arrives
    // Removes incidents that succeed or exceed retry duration
    public void IncidentQueueTick();

    // Clean up incidents targeting a removed map
    public void Notify_MapRemoved(Map map);

    public void Clear();
    public int Count { get; }
    public string DebugQueueReadout { get; }
}
```

### QueuedIncident

Each queued entry wraps a `FiringIncident` with timing data:

| Field | Description |
|---|---|
| `FiringIncident` | The incident definition and parameters |
| `fireTick` | Game tick when the incident should fire |
| `retryDurationTicks` | How long to keep retrying if fire conditions are not met |

### How Queuing Works

1. The storyteller or game code calls `IncidentQueue.Add()` with a future tick.
2. The queue sorts entries chronologically.
3. Each tick, `IncidentQueueTick()` checks if any incidents are due.
4. Due incidents attempt to fire via `Worker.CanFireNow()` and `Worker.TryExecute()`.
5. If an incident cannot fire and its retry duration has not expired, it remains in the queue.
6. Once an incident fires successfully or exceeds its retry window, it is removed.

---

## FiringIncident

`FiringIncident` is a simple data class that bundles everything needed to fire an incident.

```csharp
public class FiringIncident : IExposable
{
    public IncidentDef def;                // What incident to fire
    public IncidentParms parms;            // Runtime parameters
    public StorytellerComp source;         // Which storyteller comp generated it (not saved)

    public FiringIncident(IncidentDef def, StorytellerComp source,
                          IncidentParms parms = null);
}
```

The `source` field is transient (not serialized) and is used only for debugging and logging.

---

## Incident Selection Flow

The complete flow from storyteller to incident execution:

```
Every 1000 ticks:
  Storyteller.StorytellerTick()
    -> For each StorytellerComp:
        -> comp.MakeIntervalIncidents(target)
            -> Calculate whether to fire (MTB, on/off cycle, etc.)
            -> Select IncidentCategoryDef
            -> Generate IncidentParms (with threat points)
            -> Pick IncidentDef from category (weighted by baseChance)
            -> Yield FiringIncident
    -> For each FiringIncident:
        -> TryFire(fi)
            -> fi.def.Worker.CanFireNow(fi.parms)
            -> fi.def.Worker.TryExecute(fi.parms)
```

---

## Cooldown and Interval Mechanics

### Per-Incident Cooldown

`minRefireDays` sets a minimum interval between firings of the same incident. The game records when each incident last fired and checks this during `CanFireNow()`.

### Tag-Based Cooldown Groups

When `refireCheckTags` is set, the cooldown applies to all incidents sharing those tags. For example, multiple raid-type incidents might share a tag so that firing one raid prevents any other raid from firing for the cooldown period.

```xml
<IncidentDef>
  <defName>RaidEnemy</defName>
  <!-- ... -->
  <minRefireDays>3.8</minRefireDays>
  <refireCheckTags>
    <li>BigThreat</li>
  </refireCheckTags>
</IncidentDef>
```

### Threat Point Ranges

- **Minimum**: `minThreatPoints` on the `IncidentDef` (default 0). If current threat points are below this, the incident cannot fire.
- **Global minimum**: `StorytellerUtility.DefaultThreatPointsNow()` clamps to a minimum of 35 points.
- **Global maximum**: Threat points are clamped to a maximum of 20,000.
- **Point-scaleable**: If `pointsScaleable` is false, the incident ignores threat points entirely.

---

## Complex IncidentWorker Example: Raids

`IncidentWorker_Raid` demonstrates a complex, multi-step incident:

```csharp
public abstract class IncidentWorker_Raid : IncidentWorker_PawnsArrive
{
    // Subclasses override these:
    protected abstract bool TryResolveRaidFaction(IncidentParms parms);
    protected abstract void ResolveRaidStrategy(IncidentParms parms, PawnGroupKindDef groupKind);
    protected abstract string GetLetterLabel(IncidentParms parms);
    protected abstract string GetLetterText(IncidentParms parms);
    protected abstract LetterDef GetLetterDef();
    protected abstract void ResolveRaidPoints(IncidentParms parms);

    protected override bool TryExecuteWorker(IncidentParms parms)
    {
        // 1. Resolve raid points from threat budget
        ResolveRaidPoints(parms);

        // 2. Determine attacking faction
        if (!TryResolveRaidFaction(parms)) return false;

        // 3. Select tactical strategy (Immediate, Siege, SapperAttack, etc.)
        ResolveRaidStrategy(parms, groupKind);

        // 4. Determine arrival mode (EdgeWalk, CenterDrop, EdgeDrop, etc.)
        ResolveRaidArriveMode(parms);

        // 5. Generate raid pawns using PawnGroupMakerUtility
        List<Pawn> pawns = PawnGroupMakerUtility.GeneratePawns(parms);

        // 6. Spawn pawns and send notification letter
        // ...
        return true;
    }
}
```

This pattern of abstract methods allows `IncidentWorker_RaidEnemy`, `IncidentWorker_RaidFriendly`, and other raid types to share the same framework while customizing faction selection, strategy, and notification behavior.

---

## Harmony Patching Incidents

Common Harmony patch targets for incidents:

```csharp
// Intercept before any incident fires
[HarmonyPatch(typeof(IncidentWorker), nameof(IncidentWorker.TryExecute))]
public static class Patch_IncidentWorker_TryExecute
{
    public static bool Prefix(IncidentWorker __instance,
                              IncidentParms parms, ref bool __result)
    {
        // Return false to prevent execution
        // Set __result to control the return value
        return true;
    }

    public static void Postfix(IncidentWorker __instance,
                               IncidentParms parms, bool __result)
    {
        if (__result)
        {
            Log.Message($"Incident fired: {__instance.def.defName}");
        }
    }
}

// Modify threat points before incident generation
[HarmonyPatch(typeof(StorytellerUtility),
              nameof(StorytellerUtility.DefaultThreatPointsNow))]
public static class Patch_ThreatPoints
{
    public static void Postfix(ref float __result, IIncidentTarget target)
    {
        __result *= 1.5f; // Increase all threat points by 50%
    }
}
```
