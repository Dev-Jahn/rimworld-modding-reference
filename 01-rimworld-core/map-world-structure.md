# RimWorld Map and World Structure

## Overview

RimWorld's spatial architecture is split into two layers:

- **World**: The planet-scale view. A sphere of hex tiles representing biomes, settlements, and travel paths. Uses `WorldGrid` for tiles and `WorldObject` for entities.
- **Map**: A single colony-scale tile. A flat grid of cells (typically 250x250 to 400x400) where gameplay takes place. Uses `IntVec3` coordinates and grid-based data structures.

A `Game` instance holds one `World` and a list of active `Map` instances. Multiple maps can exist simultaneously (multiple colonies, caravan encounters, quest sites).

## World Class

The `World` class represents the entire planet:

```csharp
public class World : IIncidentTarget, IThingHolder, IExposable, ILoadReferenceable
{
    // Core data
    public WorldInfo info;                    // Planet name, seed, coverage
    public List<WorldComponent> components;   // Mod-extensible components

    // Managers
    public FactionManager factionManager;     // All factions
    public WorldPawns worldPawns;             // Pawns not on any map
    public WorldObjectsHolder worldObjects;   // Settlements, caravans, sites
    public GameConditionManager gameConditionManager;
    public StoryState storyState;
    public WorldFeatures features;            // Named features (mountains, rivers)

    // Spatial
    public WorldGrid grid;                    // Hex tile data
    public WorldPathGrid pathGrid;            // Movement cost per tile
    public WorldRenderer renderer;            // 3D rendering

    // Navigation
    public WorldPathFinder pathFinder;        // A* pathfinding
    public WorldPathPool pathPool;            // Path object pooling
    public WorldReachability reachability;    // Can-reach checks
    public WorldFloodFiller floodFiller;      // Flood fill operations

    // UI
    public WorldInterface UI;
    public WorldDebugDrawer debugDrawer;
    public WorldDynamicDrawManager dynamicDrawManager;

    // Climate
    public TileTemperaturesComp tileTemperatures;

    // Generation
    public WorldGenData genData;
    public ConfiguredTicksAbsAtGameStartCache ticksAbsCache;
}
```

### Key World Methods

```csharp
// Lifecycle
void ExposeData();           // Save/load
void ConstructComponents();  // Build all components
void FinalizeInit();         // Post-load init
void WorldTick();            // Per-tick simulation
void WorldPostTick();        // Post-tick processing
void WorldUpdate();          // Per-frame rendering

// Components
T GetComponent<T>() where T : WorldComponent;
WorldComponent GetComponent(Type type);

// Terrain queries
bool Impassable(int tileID);
bool HasCaves(int tileID);
List<ThingDef> NaturalRockTypesIn(int tileID);
Rot4 CoastDirectionAt(int tileID);

// IThingHolder
void GetDirectlyHeldThings();
void GetChildHolders(List<IThingHolder> outChildren);
```

### WorldGrid

The `WorldGrid` represents the planet's surface as a mesh of hexagonal and pentagonal tiles:

```csharp
public class WorldGrid : IExposable
{
    public int TilesCount;                    // Total tile count
    public List<Tile> tiles;                  // All tile data
    public int[] tileIDToNeighbors_offsets;   // Neighbor lookup
    public int[] tileIDToNeighbors_values;

    // Methods
    public Tile this[int tileID] { get; }     // Access tile by ID
    public bool InBounds(int tileID);
    public Vector3 GetTileCenter(int tileID);
    public float TileRadiusToAngle(float tileRadius);
    public int GetTileIDFromWorldCoords(Vector3 worldCoords);
    public void GetTileNeighbors(int tileID, List<int> outNeighbors);
    public float ApproxDistanceInTiles(int firstTile, int secondTile);
    public bool IsOnEdge(int tileID);
}
```

### Tile Structure

Each hex tile stores:

```csharp
public class Tile
{
    public BiomeDef biome;
    public float elevation;
    public Hilliness hilliness;        // Flat, SmallHills, LargeHills, Mountainous, Impassable
    public float temperature;
    public float rainfall;
    public float swampiness;
    public WorldFeature feature;
    public bool WaterCovered;
    public List<RoadLink> potentialRoads;
    public List<RiverLink> potentialRivers;

    // Derived
    public float TempAvg { get; }
    public float TempMin { get; }
    public float TempMax { get; }
}
```

### WorldObject and WorldObjectsHolder

World-level entities (settlements, caravans, quest sites) are `WorldObject` instances:

```csharp
public abstract class WorldObject : IExposable, ILoadReferenceable, ISelectable
{
    public WorldObjectDef def;
    public int ID;
    public int Tile;                         // Which hex tile
    public Faction Faction;
    public bool Destroyed;

    public virtual void Tick() { }
    public virtual void ExposeData() { }
    public virtual IEnumerable<Gizmo> GetGizmos() { ... }
}
```

Important subclasses:

| Class | Purpose |
|-------|---------|
| `Settlement` | Faction home base |
| `Caravan` | Traveling group of pawns |
| `MapParent` | WorldObject that can generate a Map (bases, encounters) |
| `Site` | Temporary quest locations |
| `TravelingTransportPods` | Transport pods in flight |
| `DestroyedSettlement` | Former settlement ruins |

```csharp
public class WorldObjectsHolder : IExposable
{
    // Access all world objects
    public List<WorldObject> AllWorldObjects { get; }

    // Type-specific access
    public List<Caravan> Caravans { get; }
    public List<Settlement> Settlements { get; }
    public List<Site> Sites { get; }

    // Management
    public void Add(WorldObject o);
    public void Remove(WorldObject o);
    public WorldObject ObjectAt(int tileID);
    public bool AnyWorldObjectAt(int tileID);
    public T WorldObjectAt<T>(int tileID) where T : WorldObject;
}
```

### WorldComponent

Extension point for mods to attach data and logic to the World:

```csharp
public class WorldComponent : IExposable
{
    public World world;

    public WorldComponent(World world)
    {
        this.world = world;
    }

    public virtual void WorldComponentTick() { }
    public virtual void WorldComponentUpdate() { }
    public virtual void WorldComponentOnGUI() { }
    public virtual void FinalizeInit() { }
    public virtual void ExposeData() { }
}
```

**Usage notes:**
- One instance per World (survives map changes)
- Automatically instantiated for all WorldComponent subclasses
- Access via `Find.World.GetComponent<MyWorldComponent>()`
- Good for tracking cross-map data (trade history, faction relations, global state)

## Map Class

The `Map` class represents a single playable area (colony, encounter, etc.):

```csharp
public sealed class Map : IIncidentTarget, IThingHolder, IExposable, ILoadReferenceable
{
    // Identity
    public int uniqueID;
    public MapInfo info;

    // Components (mod-extensible)
    public List<MapComponent> components;
}
```

### Map Managers

The Map holds dozens of manager objects for different subsystems:

#### Thing Management

```csharp
public ListerThings listerThings;       // All things by category/def
public ListerBuildings listerBuildings;  // All buildings
public ListerBuildingsRepairable listerBuildingsRepairable;
public ListerHaulables listerHaulables;  // Things needing hauling
public ListerMergeables listerMergeables;
public ListerFilthInHomeArea listerFilthInHomeArea;
public MapPawns mapPawns;               // All pawns on this map
public ThingOwner spawnedThings;         // Direct thing ownership
public ThingGrid thingGrid;             // Cell → things lookup
public GatherSpotLister gatherSpotLister;
```

#### Spatial Grids

```csharp
public CellIndices cellIndices;          // Cell ↔ index conversion
public TerrainGrid terrainGrid;          // Terrain per cell
public RoofGrid roofGrid;               // Roof status per cell
public FogGrid fogGrid;                 // Fog of war
public SnowGrid snowGrid;               // Snow depth per cell
public FertilityGrid fertilityGrid;     // Plant growth rate
public DeepResourceGrid deepResourceGrid; // Underground resources
public CoverGrid coverGrid;             // Cover values
public EdificeGrid edificeGrid;         // Building per cell
public BlueprintGrid blueprintGrid;     // Blueprints per cell
public GlowGrid glowGrid;              // Light levels
public PathGrid pathGrid;               // Pathfinding costs
public ExitMapGrid exitMapGrid;         // Map exit points
public AvoidGrid avoidGrid;             // Danger avoidance
public LinkGrid linkGrid;               // Graphic linking
public PowerNetGrid powerNetGrid;       // Power network cells
```

#### Region System

```csharp
public RegionGrid regionGrid;            // Cell → Region mapping
public RegionMaker regionMaker;          // Region construction
public RegionAndRoomUpdater regionAndRoomUpdater;
public RegionLinkDatabase regionLinkDatabase;
public RegionDirtyer regionDirtyer;      // Marks regions for rebuild
public Reachability reachability;        // Can-reach queries
```

#### Pathfinding

```csharp
public PathFinder pathFinder;            // A* pathfinding
public PawnPathPool pawnPathPool;        // Path object pooling
```

#### Weather and Environment

```csharp
public WeatherManager weatherManager;
public WeatherDecider weatherDecider;
public MapTemperature mapTemperature;
public TemperatureCache temperatureCache;
public WindManager windManager;
public SkyManager skyManager;
public SteadyEnvironmentEffects steadyEnvironmentEffects;
```

#### Economy and Security

```csharp
public ResourceCounter resourceCounter;
public WealthWatcher wealthWatcher;
public StrengthWatcher strengthWatcher;
public DangerWatcher dangerWatcher;
public DamageWatcher damageWatcher;
public FireWatcher fireWatcher;
public StoryState storyState;
```

#### Rendering

```csharp
public DynamicDrawManager dynamicDrawManager;
public MapDrawer mapDrawer;
public OverlayDrawer overlayDrawer;
public GlowFlooder glowFlooder;
public FloodFiller floodFiller;
public DebugCellDrawer debugDrawer;
```

#### Designation and Zones

```csharp
public DesignationManager designationManager;
public ZoneManager zoneManager;
public AreaManager areaManager;
```

#### Reservations

```csharp
public ReservationManager reservationManager;
public PawnDestinationReservationManager pawnDestinationReservationManager;
public PhysicalInteractionReservationManager physicalInteractionReservationManager;
public AttackTargetReservationManager attackTargetReservationManager;
public HaulDestinationManager haulDestinationManager;
```

#### AI and Events

```csharp
public LordManager lordManager;
public PassingShipManager passingShipManager;
public GameConditionManager gameConditionManager;
public VoluntarilyJoinableLordsStarter lordsStarter;
public AttackTargetsCache attackTargetsCache;
public TooltipGiverList tooltipGiverList;
```

#### Spawners

```csharp
public WildAnimalSpawner wildAnimalSpawner;
public WildPlantSpawner wildPlantSpawner;
```

#### Misc

```csharp
public MapFileCompressor compressor;
public AutoBuildRoofAreaSetter autoBuildRoofAreaSetter;
public RoofCollapseBufferResolver roofCollapseBufferResolver;
public RoofCollapseBuffer roofCollapseBuffer;
public PowerNetManager powerNetManager;
public MoteCounter moteCounter;
public ItemAvailability itemAvailability;
public MapCellsInRandomOrder cellsInRandomOrder;
public RememberedCameraPos rememberedCameraPos;
public MineStrikeManager mineStrikeManager;
public RoadInfo roadInfo;
public WaterInfo waterInfo;
public RetainedCaravanData retainedCaravanData;
```

### Key Map Properties

```csharp
public int Index { get; }                 // Index in Game.Maps list
public IntVec3 Size { get; }              // Map dimensions (e.g., 250x1x250)
public IntVec3 Center { get; }            // Center cell
public int Area { get; }                  // Total cells (Size.x * Size.z)
public int Tile { get; }                  // World tile this map is on
public Tile TileInfo { get; }             // World tile data
public BiomeDef Biome { get; }            // Biome
public bool IsPlayerHome { get; }         // Is this a player colony
public MapParent Parent { get; }          // WorldObject owning this map
public Faction ParentFaction { get; }     // Faction controlling the tile
```

### Key Map Methods

```csharp
void ConstructComponents();               // Build all managers/grids
void FinalizeInit();                      // Post-load initialization
void FinalizeLoading();                   // Post-load from save file
void MapPreTick();                        // Before thing ticking
void MapPostTick();                       // After thing ticking
void MapUpdate();                         // Per-frame rendering/UI
void ExposeData();                        // Save/load

T GetComponent<T>() where T : MapComponent;
MapComponent GetComponent(Type type);

IEnumerator<IntVec3> GetEnumerator();     // Iterate all cells
```

## Cell System

### IntVec3

The fundamental spatial coordinate type for map cells:

```csharp
public struct IntVec3 : IEquatable<IntVec3>
{
    public int x;  // East-West
    public int y;  // Altitude (usually 0 for ground)
    public int z;  // North-South

    // Constructors
    public IntVec3(int x, int y, int z);
    public IntVec3(Vector3 v);  // From Unity world position

    // Constants
    public static IntVec3 Zero;
    public static IntVec3 North;
    public static IntVec3 East;
    public static IntVec3 South;
    public static IntVec3 West;
    public static IntVec3 Invalid;

    // Conversions
    public Vector3 ToVector3();
    public Vector3 ToVector3Shifted();      // Center of cell
    public Vector3 ToVector3ShiftedWithAltitude(float altitude);

    // Distance
    public float DistanceTo(IntVec3 other);
    public float DistanceToSquared(IntVec3 other);
    public int DistanceToManhattan(IntVec3 other);

    // Grid helpers
    public bool InBounds(Map map);
    public bool IsValid { get; }
    public Rot4 RotationTo(IntVec3 target);
}
```

### CellIndices

Converts between `IntVec3` coordinates and flat array indices:

```csharp
public class CellIndices
{
    public int NumGridCells { get; }
    public int CellToIndex(IntVec3 c);          // 2D → 1D
    public IntVec3 IndexToCell(int ind);         // 1D → 2D
    public int CellToIndex(int x, int z);
}

// Usage: most grids store data in flat arrays for performance
// index = z * mapSizeX + x
```

### CellRect

A rectangular selection of cells:

```csharp
public struct CellRect
{
    public int minX, maxX, minZ, maxZ;

    // Factory methods
    public static CellRect CenteredOn(IntVec3 center, int radius);
    public static CellRect CenteredOn(IntVec3 center, int width, int height);
    public static CellRect WholeMap(Map map);

    // Properties
    public int Width { get; }
    public int Height { get; }
    public int Area { get; }
    public IntVec3 CenterCell { get; }
    public IEnumerable<IntVec3> Cells { get; }
    public IEnumerable<IntVec3> EdgeCells { get; }
    public IEnumerable<IntVec3> CornerCells { get; }

    // Operations
    public bool Contains(IntVec3 c);
    public CellRect ExpandedBy(int dist);
    public CellRect ContractedBy(int dist);
    public CellRect ClipInsideMap(Map map);
    public bool Overlaps(CellRect other);
    public CellRect Intersect(CellRect other);
}
```

### Cell Utility Methods

```csharp
// Get things at a cell
List<Thing> things = cell.GetThingList(map);
Terrain terrain = cell.GetTerrain(map);
Room room = cell.GetRoom(map);
Building edifice = cell.GetEdifice(map);
Thing firstThing = cell.GetFirstThing<Building_Door>(map);

// Cell properties
bool walkable = cell.Walkable(map);
bool standable = cell.Standable(map);
bool roofed = cell.Roofed(map);
bool foggy = cell.Fogged(map);
float temperature = GenTemperature.GetTemperatureForCell(cell, map);
float light = map.glowGrid.GameGlowAt(cell);

// Neighboring cells
IntVec3 north = cell + IntVec3.North;
List<IntVec3> adjacentCells = GenAdj.CellsAdjacent8Way(cell);
List<IntVec3> cardinalCells = GenAdj.CellsAdjacentCardinal(cell);
```

## Region/Room/District System

RimWorld divides each map into spatial regions for efficient pathfinding and area queries.

### Region

A contiguous group of walkable cells, typically up to 12x12 cells. Regions are the fundamental unit of the spatial partitioning system:

```csharp
public class Region
{
    public int id;
    public RegionType type;          // Normal, ImpassableFreeform, Portal (doors)
    public Map map;
    public Room Room;                // Which room this region belongs to
    public District District;        // Which district (1.4+)
    public List<RegionLink> links;   // Connections to adjacent regions

    // Queries
    public bool Allows(TraverseParms tp, bool isDestination);
    public IEnumerable<IntVec3> Cells { get; }
    public int CellCount { get; }
    public bool IsDoorway { get; }
    public bool IsFenceGate { get; }

    // Traversal
    public void DangerFor(Pawn pawn);
    public float extentsClose;       // BFS distance from center
    public float extentsLimit;
}
```

### RegionType

```csharp
[Flags]
public enum RegionType
{
    None = 0,
    ImpassableFreeform = 1,   // Walls, rock
    Normal = 2,                // Walkable terrain
    Portal = 4,                // Doors (connect two Normal regions)
    Set_Passable = Normal | Portal,
    Set_All = ImpassableFreeform | Normal | Portal
}
```

### Room

A set of connected regions enclosed by walls/doors. Rooms are the basis for the indoor/outdoor system:

```csharp
public class Room
{
    public int ID;
    public List<Region> Regions;
    public List<Room> Neighbors;
    public Map Map;

    // Properties
    public int CellCount { get; }
    public float Temperature { get; }
    public bool UsesOutdoorTemperature { get; }
    public bool PsychologicallyOutdoors { get; }
    public bool OutdoorsForWork { get; }
    public RoomStatScoreStage GetStatScoreStage(RoomStatDef stat);

    // Impressiveness, beauty, cleanliness, etc.
    public float GetStat(RoomStatDef stat);

    // Containment
    public bool ContainsCell(IntVec3 cell);
    public IEnumerable<IntVec3> Cells { get; }
    public IEnumerable<Thing> ContainedThings(ThingDef def);
    public IEnumerable<Building_Bed> ContainedBeds { get; }

    // Role determination
    public RoomRoleDef Role { get; }  // Bedroom, Kitchen, Prison, etc.
}
```

### Room Detection

A room is defined as a space fully enclosed by impassable objects (walls, doors, rock, coolers). Key rules:

- Diagonal gaps do NOT break room enclosure (corners don't need filling)
- A room that is at least 75% roofed is considered "indoors"
- Open areas with no enclosure are part of the "outside" pseudo-room
- Doors connect two rooms but maintain the room boundary

### District (RimWorld 1.4+)

Districts are a grouping layer above rooms, introduced in 1.4. A district can contain multiple rooms connected by open doorways. Districts are used for temperature equalization and shared room stats.

### Region Grid

```csharp
public class RegionGrid
{
    private Region[] regionGrid;          // One region per cell

    public Region GetRegionAt(IntVec3 c);
    public Region GetValidRegionAt(IntVec3 c);
    public Region GetRegionAt_NoRebuild_InvalidAllowed(IntVec3 c);
    public void SetRegionAt(IntVec3 c, Region region);
}
```

### Reachability

The `Reachability` class provides efficient can-reach queries using the region graph:

```csharp
public class Reachability
{
    // Can pawn reach target?
    public bool CanReach(IntVec3 start, LocalTargetInfo dest,
        PathEndMode peMode, TraverseParms traverseParams);

    // Can reach from any cell in the start region?
    public bool CanReachColony(IntVec3 c);

    // Can reach map edge (for fleeing)?
    public bool CanReachMapEdge(IntVec3 c, TraverseParms tp);

    // Flood-fill reachable cells
    public bool CanReachUnfogged(IntVec3 c, TraverseParms tp);
}
```

The region-based approach means reachability checks are fast (traversing region graph, not individual cells). RimWorld estimates distance by counting regions traversed.

### How Regions Work

1. Map is divided into ~12x12 cell regions
2. Each region knows its neighbors via `RegionLink` objects
3. Doors create "Portal" regions connecting two sides
4. When walls/doors change, affected regions are rebuilt (`RegionDirtyer`)
5. Pathfinding first checks region-level reachability, then does cell-level A* within reachable regions

## Terrain System

### TerrainGrid

```csharp
public class TerrainGrid : IExposable
{
    private TerrainDef[] topGrid;          // Current terrain per cell
    private TerrainDef[] underGrid;        // Original terrain (under floors)

    public TerrainDef TerrainAt(IntVec3 c);
    public TerrainDef UnderTerrainAt(IntVec3 c);
    public void SetTerrain(IntVec3 c, TerrainDef newTerrain);
    public void SetUnderTerrain(IntVec3 c, TerrainDef newTerrain);
    public void RemoveTopLayer(IntVec3 c, bool doLeavings = true);
    public bool CanRemoveTopLayerAt(IntVec3 c);
}
```

### TerrainDef Properties

```csharp
public class TerrainDef : BuildableDef
{
    public bool layerable;           // Can be placed over other terrain
    public string scatterType;       // Natural scatter pattern
    public float fertility;          // Plant growth multiplier
    public bool holdSnow;
    public bool extinguishesFire;
    public List<ThingDefCountClass> costList; // Building cost
    public float pathCost;           // Movement cost
    public bool passability;
}
```

## Things Placement

Things (items, buildings, pawns, plants, projectiles, etc.) are placed on cells:

### Thing Spawning

```csharp
// Spawn a thing at a position
GenSpawn.Spawn(thingDef, position, map, rotation);
GenSpawn.Spawn(thingInstance, position, map);

// Spawn with specific parameters
Thing thing = ThingMaker.MakeThing(ThingDefOf.Steel);
thing.stackCount = 50;
GenSpawn.Spawn(thing, position, map, WipeMode.Vanish);
```

### ThingGrid

Maps cells to lists of things occupying them:

```csharp
// Get all things at a cell
List<Thing> list = map.thingGrid.ThingsListAt(cell);
List<Thing> list = map.thingGrid.ThingsListAtFast(cell); // No null check

// Get specific thing types
Thing building = cell.GetEdifice(map);         // Building at cell
Thing firstItem = cell.GetFirstItem(map);      // First item at cell
Thing firstHaulable = cell.GetFirstHaulable(map);
```

### ListerThings

Global lists of things by def or category:

```csharp
// All things of a specific def
List<Thing> steelOnMap = map.listerThings.ThingsOfDef(ThingDefOf.Steel);

// All things in a category
List<Thing> allWeapons = map.listerThings.ThingsInGroup(ThingRequestGroup.Weapon);

// All things matching a request
ThingRequest req = ThingRequest.ForDef(ThingDefOf.MealSurvivalPack);
List<Thing> meals = map.listerThings.ThingsMatching(req);
```

## Zone System

Zones are player-defined contiguous areas of cells for specific purposes:

```csharp
public abstract class Zone : IExposable, ISelectable
{
    public string label;
    public List<IntVec3> cells;
    public Map Map;
    public ZoneManager zoneManager;

    public virtual void AddCell(IntVec3 cell);
    public virtual void RemoveCell(IntVec3 cell);
    public bool ContainsCell(IntVec3 cell);
}
```

### Built-in Zone Types

| Zone Class | Purpose |
|------------|---------|
| `Zone_Stockpile` | Item storage zones with priority and filters |
| `Zone_Growing` | Agricultural planting zones |

### ZoneManager

```csharp
public class ZoneManager : IExposable
{
    public List<Zone> AllZones;

    public Zone ZoneAt(IntVec3 cell);
    public void RegisterZone(Zone zone);
    public void DeregisterZone(Zone zone);
}
```

### Key Properties

- Zones are always contiguous (connected cells)
- Zones cannot overlap other zones
- Zones are per-map (each map has its own ZoneManager)
- Stockpile zones have `StorageSettings` for filtering allowed items

## Area System

Areas are player-defined sets of cells that can be non-contiguous. Used for pawn restrictions:

```csharp
public abstract class Area : IExposable, ICellBoolGiver
{
    public string Label;
    public Map Map;
    public int ID;

    public bool this[IntVec3 cell] { get; set; }  // Is cell in area?
    public bool this[int cellIndex] { get; set; }

    public int TrueCount { get; }                   // Cells in area
    public IEnumerable<IntVec3> ActiveCells { get; }

    public void Invert();
    public void Delete();
}
```

### Built-in Area Types

| Area Class | Purpose |
|------------|---------|
| `Area_Home` | Home area (auto-cleaned, firefighting) |
| `Area_BuildRoof` | Where roofs should be built |
| `Area_NoRoof` | Where roofs should NOT be built |
| `Area_SnowClear` | Where snow should be cleared |
| `Area_Allowed` | Player-defined restriction areas for pawns |

### AreaManager

```csharp
public class AreaManager : IExposable
{
    public List<Area> AllAreas;
    public Area_Home Home;
    public Area_BuildRoof BuildRoof;
    public Area_NoRoof NoRoof;
    public Area_SnowClear SnowClear;

    public Area GetLabeled(string label);
    public bool CanMakeNewAllowed(out string reason);
    public Area_Allowed MakeNewAllowed(AllowedAreaMode mode);
}
```

### Zones vs Areas

| Feature | Zone | Area |
|---------|------|------|
| Contiguous required | Yes | No |
| Overlapping allowed | No | Yes (different types) |
| Used for | Stockpiles, growing | Pawn restrictions, cleaning |
| Can be non-contiguous | No | Yes |

## MapComponent

Extension point for mods to add per-map data and logic:

```csharp
public class MapComponent : IExposable
{
    public Map map;

    public MapComponent(Map map)
    {
        this.map = map;
    }

    // Lifecycle
    public virtual void MapComponentTick() { }       // Every tick
    public virtual void MapComponentUpdate() { }     // Every frame
    public virtual void MapComponentOnGUI() { }      // GUI rendering
    public virtual void MapGenerated() { }           // After map generation
    public virtual void FinalizeInit() { }           // After load complete
    public virtual void ExposeData() { }             // Save/load
}
```

### Important Notes

- Each active map creates its own instance of every MapComponent
- MapComponents are lost when a map is abandoned (player leaves the tile)
- Use `WorldComponent` for data that must persist across maps
- Access via `map.GetComponent<MyMapComponent>()`
- Auto-injection: If a MapComponent is missing from a loaded save, RimWorld creates it automatically

### Example

```csharp
public class DialogueMapComponent : MapComponent
{
    private Dictionary<Pawn, int> lastDialogueTick = new();

    public DialogueMapComponent(Map map) : base(map) { }

    public override void MapComponentTick()
    {
        if (Find.TickManager.TicksGame % 250 == 0)
        {
            CleanUpDestroyedPawns();
        }
    }

    public override void ExposeData()
    {
        base.ExposeData();
        Scribe_Collections.Look(ref lastDialogueTick, "lastDialogueTick",
            LookMode.Reference, LookMode.Value);

        if (Scribe.mode == LoadSaveMode.PostLoadInit)
        {
            lastDialogueTick ??= new Dictionary<Pawn, int>();
            lastDialogueTick.RemoveAll(kvp => kvp.Key == null);
        }
    }
}
```

## Practical Quick Reference

### Accessing Map Data

```csharp
// Get current map
Map map = Find.CurrentMap;

// Get all maps
List<Map> maps = Find.Maps;

// Get map by world tile
Map map = Current.Game.FindMap(worldTileId);

// Check if player home
if (map.IsPlayerHome) { ... }

// Get biome
BiomeDef biome = map.Biome;

// Get weather
WeatherDef weather = map.weatherManager.curWeather;
float temperature = map.mapTemperature.OutdoorTemp;
```

### Accessing World Data

```csharp
// Get world
World world = Find.World;

// Get tile info
Tile tile = Find.WorldGrid[tileId];
BiomeDef biome = tile.biome;

// Get all settlements
var settlements = Find.WorldObjects.Settlements;

// Get player faction
Faction playerFaction = Faction.OfPlayer;

// Get all factions
List<Faction> factions = Find.FactionManager.AllFactions.ToList();
```
