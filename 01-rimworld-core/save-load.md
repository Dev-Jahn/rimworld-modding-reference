# RimWorld Save/Load System

## Overview

RimWorld uses a custom XML-based serialization system called "Scribe" to save and load game state. The system is built around the `IExposable` interface and a family of static `Scribe_*` helper classes. Save files use the `.rws` extension and are human-readable XML.

## IExposable Interface

Any class that needs to persist data must implement `IExposable`:

```csharp
public interface IExposable
{
    void ExposeData();
}
```

The `ExposeData()` method is called during both saving and loading. Within this method, you use `Scribe_*` helper methods to declare which fields should be persisted.

### Determining Save vs Load Mode

Inside `ExposeData()`, the current operation is determined by `Scribe.mode`:

```csharp
public override void ExposeData()
{
    Scribe_Values.Look(ref myValue, "myValue");

    if (Scribe.mode == LoadSaveMode.PostLoadInit)
    {
        // Runs after all loading is complete
        // Good place for post-load initialization
        RecalculateCaches();
    }
}
```

### LoadSaveMode Enum

```csharp
public enum LoadSaveMode
{
    Inactive,           // No save/load in progress
    Saving,             // Currently writing to file
    LoadingVars,        // Loading simple values from XML
    ResolvingCrossRefs, // Resolving references to other objects
    PostLoadInit        // Post-load initialization phase
}
```

The save/load cycle runs through these modes in order:

1. **Saving**: `ExposeData()` called once; `Scribe_*` methods write XML
2. **LoadingVars**: `ExposeData()` called; `Scribe_*` methods read XML values
3. **ResolvingCrossRefs**: `ExposeData()` called again; `Scribe_References` resolves object pointers
4. **PostLoadInit**: `ExposeData()` called again; allows cache rebuilding

## ScribeSaver and ScribeLoader

### ScribeSaver

Manages the XML writing process:

```csharp
public class ScribeSaver
{
    public XmlWriter writer;

    public void InitSaving(string filePath, string documentElementName);
    public void FinalizeSaving();
    public void WriteElement(string elementName, string value);
    public void EnterNode(string nodeName);
    public void ExitNode();
}
```

### ScribeLoader

Manages the XML reading process:

```csharp
public class ScribeLoader
{
    public XmlNode curXmlParent;
    public string curPathRelToParent;

    public void InitLoading(string filePath);
    public void FinalizeLoading();
    public void EnterNode(string nodeName);
    public void ExitNode();
}
```

## Scribe_Values

Handles serialization of simple value types. Supported types include:

- **Primitives**: `int`, `float`, `double`, `bool`, `long`, `sbyte`, `byte`
- **Strings**: `string`
- **Enums**: Any enum type
- **Structs**: `IntVec3`, `IntVec2`, `Vector2`, `Vector3`, `Rect`, `Color`, `ColorInt`, `Rot4`, `CellRect`, `CurvePoint`, `FloatRange`, `IntRange`, `QualityRange`
- **Special**: `System.Type`, `PublishedFileId_t`

### Signature

```csharp
public static class Scribe_Values
{
    public static void Look<T>(ref T value, string label, T defaultValue = default, bool forceSave = false);
}
```

### Parameters

| Parameter | Description |
|-----------|-------------|
| `ref value` | Reference to the field to save/load |
| `label` | Unique XML tag name for this value |
| `defaultValue` | Value to use if tag is missing on load; value is not saved if it equals this (optimization) |
| `forceSave` | If true, always writes the value even if it matches the default |

### Examples

```csharp
public class MyComponent : GameComponent, IExposable
{
    private int counter;
    private float threshold = 0.5f;
    private bool isActive;
    private string playerName;
    private IntVec3 savedPosition;
    private MyEnum currentState;

    public override void ExposeData()
    {
        // Basic value
        Scribe_Values.Look(ref counter, "counter", 0);

        // Float with non-zero default
        Scribe_Values.Look(ref threshold, "threshold", 0.5f);

        // Boolean
        Scribe_Values.Look(ref isActive, "isActive", false);

        // String
        Scribe_Values.Look(ref playerName, "playerName", "");

        // Struct
        Scribe_Values.Look(ref savedPosition, "savedPosition", IntVec3.Invalid);

        // Enum
        Scribe_Values.Look(ref currentState, "currentState", MyEnum.Default);

        // Force save even when matching default
        Scribe_Values.Look(ref counter, "counter", 0, forceSave: true);
    }
}
```

## Scribe_Defs

Saves references to Def objects. Only the `defName` string is stored in the save file, and the Def reference is resolved on load by looking it up in the DefDatabase.

### Signature

```csharp
public static class Scribe_Defs
{
    public static void Look<T>(ref T value, string label) where T : Def, new();
}
```

### Example

```csharp
private ThingDef requiredMaterial;
private RecipeDef currentRecipe;
private ResearchProjectDef targetResearch;

public override void ExposeData()
{
    Scribe_Defs.Look(ref requiredMaterial, "requiredMaterial");
    Scribe_Defs.Look(ref currentRecipe, "currentRecipe");
    Scribe_Defs.Look(ref targetResearch, "targetResearch");
}
```

### Save File Output

```xml
<requiredMaterial>Steel</requiredMaterial>
<currentRecipe>Make_ComponentIndustrial</currentRecipe>
<targetResearch>MicroelectronicsBasics</targetResearch>
```

## Scribe_References

Saves references to objects that implement `ILoadReferenceable`. The object must be saved/spawned somewhere else -- only the reference ID is stored.

### ILoadReferenceable

```csharp
public interface ILoadReferenceable
{
    string GetUniqueLoadID();
}
```

All `Thing` subclasses implement this (using `ThingIDMaker`). Pawns, buildings, items, and other spawned things are all `ILoadReferenceable`.

### Signature

```csharp
public static class Scribe_References
{
    public static void Look<T>(ref T refee, string label, bool saveDestroyedThings = false)
        where T : ILoadReferenceable;
}
```

### Parameters

| Parameter | Description |
|-----------|-------------|
| `ref refee` | Reference to the field |
| `label` | XML tag name |
| `saveDestroyedThings` | If true, saves reference even if the object is destroyed |

### Example

```csharp
private Pawn targetPawn;
private Thing heldItem;
private Building_WorkTable workbench;

public override void ExposeData()
{
    Scribe_References.Look(ref targetPawn, "targetPawn");
    Scribe_References.Look(ref heldItem, "heldItem");
    Scribe_References.Look(ref workbench, "workbench");
}
```

### How It Works

1. **Saving**: Writes the object's `GetUniqueLoadID()` string (e.g., `"Thing_Pawn_12345"`)
2. **LoadingVars**: Reads the ID string and queues a cross-reference request
3. **ResolvingCrossRefs**: Looks up the actual object by ID and assigns the reference

### Important

- The referenced object must exist somewhere in the save file
- If the object was destroyed and not saved, the reference will be null on load
- Use `saveDestroyedThings: true` if you need to track destroyed things

## Scribe_Deep

Saves objects that implement `IExposable` by fully serializing them inline. Use this for objects that are NOT saved elsewhere (not spawned, not in another container).

### Signature

```csharp
public static class Scribe_Deep
{
    public static void Look<T>(ref T target, string label, params object[] ctorArgs)
        where T : IExposable;

    public static void Look<T>(ref T target, bool saveDestroyedThings,
        string label, params object[] ctorArgs)
        where T : IExposable;
}
```

### Parameters

| Parameter | Description |
|-----------|-------------|
| `ref target` | Reference to the IExposable object |
| `label` | XML tag name |
| `saveDestroyedThings` | Save even if Thing is destroyed |
| `ctorArgs` | Constructor arguments for creating instance on load |

### Example

```csharp
public class MyData : IExposable
{
    public int value;
    public string name;

    public void ExposeData()
    {
        Scribe_Values.Look(ref value, "value");
        Scribe_Values.Look(ref name, "name");
    }
}

public class MyComponent : GameComponent
{
    private MyData customData;

    public override void ExposeData()
    {
        Scribe_Deep.Look(ref customData, "customData");
    }
}
```

### When to Use Deep vs Reference

| Situation | Use |
|-----------|-----|
| Object is spawned on a map | `Scribe_References` |
| Object is in another save container | `Scribe_References` |
| Object is only stored in your field | `Scribe_Deep` |
| Object is a Def | `Scribe_Defs` |
| Object is a primitive/value type | `Scribe_Values` |

## Scribe_Collections

Saves collections (List, Dictionary, HashSet, Stack) with configurable serialization modes for elements.

### Signature

```csharp
public static class Scribe_Collections
{
    // Lists
    public static void Look<T>(ref List<T> list, string label, LookMode lookMode,
        params object[] ctorArgs);

    // Dictionaries
    public static void Look<K, V>(ref Dictionary<K, V> dict, string label,
        LookMode keyLookMode, LookMode valueLookMode,
        ref List<K> keysWorkingList, ref List<V> valuesWorkingList);

    // HashSets
    public static void Look<T>(ref HashSet<T> valueHashSet, string label,
        LookMode lookMode);

    // Stacks
    public static void Look<T>(ref Stack<T> valueStack, string label,
        LookMode lookMode);
}
```

### LookMode Enum

```csharp
public enum LookMode
{
    Undefined,
    Value,         // Scribe_Values -- simple types
    Deep,          // Scribe_Deep -- IExposable objects
    Reference,     // Scribe_References -- ILoadReferenceable
    Def,           // Scribe_Defs -- Def references
    BodyPart,      // Special body part reference
    LocalTargetInfo, // LocalTargetInfo (cell or thing)
    TargetInfo,    // TargetInfo
    GlobalTargetInfo // GlobalTargetInfo (world-level)
}
```

### List Examples

```csharp
private List<int> scores;
private List<Pawn> allies;
private List<ThingDef> allowedMaterials;
private List<MyData> records;

public override void ExposeData()
{
    // List of values
    Scribe_Collections.Look(ref scores, "scores", LookMode.Value);

    // List of references (pawns must be saved elsewhere)
    Scribe_Collections.Look(ref allies, "allies", LookMode.Reference);

    // List of defs
    Scribe_Collections.Look(ref allowedMaterials, "allowedMaterials", LookMode.Def);

    // List of deep-saved IExposable objects
    Scribe_Collections.Look(ref records, "records", LookMode.Deep);
}
```

### Dictionary Examples

```csharp
private Dictionary<Pawn, int> pawnScores;
private Dictionary<string, ThingDef> namedDefs;

// Working lists required for dictionaries with Reference keys/values
private List<Pawn> tmpPawnKeys;
private List<int> tmpIntValues;

public override void ExposeData()
{
    // Dict with Reference keys and Value values
    Scribe_Collections.Look(ref pawnScores, "pawnScores",
        LookMode.Reference, LookMode.Value,
        ref tmpPawnKeys, ref tmpIntValues);

    // Dict with Value keys and Def values
    Scribe_Collections.Look(ref namedDefs, "namedDefs",
        LookMode.Value, LookMode.Def);
}
```

### Important Notes on Collections

1. **Null handling**: Collections may be null after load; always null-check or initialize in `PostLoadInit`
2. **Dictionary working lists**: Required when using `LookMode.Reference` for keys or values
3. **Empty collections**: Empty lists/dicts are typically not written to save file
4. **Null elements**: Reference lists may contain null entries after load if referenced objects were destroyed

## Scribe_TargetInfo

Handles special RimWorld targeting types that can represent either a cell position or a Thing:

```csharp
public static class Scribe_TargetInfo
{
    public static void Look(ref LocalTargetInfo value, string label);
    public static void Look(ref TargetInfo value, string label);
    public static void Look(ref GlobalTargetInfo value, string label);
}
```

### Target Info Types

| Type | Scope | Can Reference |
|------|-------|---------------|
| `LocalTargetInfo` | Single map | IntVec3 cell or Thing |
| `TargetInfo` | Single map | IntVec3 cell or Thing, plus Map reference |
| `GlobalTargetInfo` | World-wide | World tile, WorldObject, or map-level TargetInfo |

### Example

```csharp
private LocalTargetInfo attackTarget;
private GlobalTargetInfo questDestination;

public override void ExposeData()
{
    Scribe_TargetInfo.Look(ref attackTarget, "attackTarget");
    Scribe_TargetInfo.Look(ref questDestination, "questDestination");
}
```

## Cross-Referencing During Load

The load process happens in multiple passes to resolve inter-object references:

### Pass 1: LoadingVars

- XML is parsed into objects
- Simple values (`Scribe_Values`, `Scribe_Defs`) are resolved immediately
- References (`Scribe_References`) register a cross-reference request with `CrossRefHandler`
- Deep objects (`Scribe_Deep`) recursively load their children

### Pass 2: ResolvingCrossRefs

- `CrossRefHandler` iterates all pending reference requests
- Each request is matched to an `ILoadReferenceable` by its unique load ID
- References are assigned to their target fields
- If a referenced object cannot be found, the field is set to null and a warning is logged

### Pass 3: PostLoadInit

- `ExposeData()` is called one final time with `Scribe.mode == LoadSaveMode.PostLoadInit`
- Mods can rebuild caches, validate state, handle null references
- Collections can be initialized if they loaded as null

### Cross-Reference Resolution Order

```
1. Game.ExposeData()
   - Game managers exposed
2. World.ExposeData()
   - World components, factions, world pawns
3. Maps (each map):
   - Map.ExposeData()
   - Things within each map
   - MapComponents
4. CrossRefHandler resolves ALL pending references
5. PostLoadInit for all IExposable objects
```

## Save File Format

### File Location

```
Windows:  C:\Users\<User>\AppData\LocalLow\Ludeon Studios\RimWorld by Ludeon Studios\Saves\
macOS:    ~/Library/Application Support/RimWorld by Ludeon Studios/Saves/
Linux:    ~/.config/unity3d/Ludeon Studios/RimWorld by Ludeon Studios/Saves/
```

### Top-Level Structure

```xml
<?xml version="1.0" encoding="utf-8"?>
<savegame>
    <meta>
        <gameVersion>1.5.4104 rev435</gameVersion>
        <modIds>
            <li>ludeon.rimworld</li>
            <li>ludeon.rimworld.royalty</li>
            <li>author.mymod</li>
        </modIds>
        <modNames>
            <li>Core</li>
            <li>Royalty</li>
            <li>My Mod</li>
        </modNames>
    </meta>
    <game>
        <currentMapIndex>0</currentMapIndex>
        <info> ... </info>
        <rules> ... </rules>
        <scenario> ... </scenario>
        <tickManager>
            <ticksGame>285430</ticksGame>
            <gameStartAbsTick>3600000</gameStartAbsTick>
        </tickManager>
        <playSettings> ... </playSettings>
        <storyWatcher> ... </storyWatcher>
        <gameEnder />
        <letterStack> ... </letterStack>
        <researchManager> ... </researchManager>
        <storyteller> ... </storyteller>
        <history> ... </history>
        <taleManager> ... </taleManager>
        <playLog> ... </playLog>
        <battleLog> ... </battleLog>
        <outfitDatabase> ... </outfitDatabase>
        <drugPolicyDatabase> ... </drugPolicyDatabase>
        <foodRestrictionDatabase> ... </foodRestrictionDatabase>
        <tutor> ... </tutor>
        <dateNotifier> ... </dateNotifier>
        <questManager> ... </questManager>
        <components>
            <li Class="MyNamespace.MyGameComponent">
                <myField>42</myField>
            </li>
        </components>
        <world>
            <info> ... </info>
            <grid> ... </grid>
            <factionManager> ... </factionManager>
            <worldPawns> ... </worldPawns>
            <worldObjects> ... </worldObjects>
            <components> ... </components>
        </world>
        <maps>
            <li>
                <uniqueID>0</uniqueID>
                <info> ... </info>
                <things>
                    <thing Class="Pawn">
                        <id>Pawn_12345</id>
                        <def>Human</def>
                        <!-- ... pawn data ... -->
                    </thing>
                    <thing Class="Building_Door">
                        <id>Thing_67890</id>
                        <def>Door</def>
                        <pos>(15, 0, 22)</pos>
                    </thing>
                    <!-- thousands more things -->
                </things>
                <components> ... </components>
                <zoneManager> ... </zoneManager>
                <areaManager> ... </areaManager>
                <designationManager> ... </designationManager>
            </li>
        </maps>
        <cameraMap>
            <rootPos>(120.5, 15.0, 100.3)</rootPos>
            <rootSize>24.0</rootSize>
        </cameraMap>
    </game>
</savegame>
```

### Key Sections

| Section | Contents |
|---------|----------|
| `<meta>` | Game version, mod list (for compatibility checking) |
| `<tickManager>` | Current tick count, start time |
| `<world>` | World grid, factions, world pawns, world objects |
| `<maps>` | Per-map data: things, terrain, zones, areas, designations |
| `<things>` | All spawned Things (items, buildings, pawns, plants) |
| `<components>` | Mod-added GameComponents / MapComponents / WorldComponents |

## Common Patterns

### ExposeData in ThingComp

```csharp
public class MyComp : ThingComp
{
    private int charge;
    private Pawn lastUser;
    private List<ThingDef> acceptedTypes;

    public override void PostExposeData()
    {
        base.PostExposeData();
        Scribe_Values.Look(ref charge, "charge", 0);
        Scribe_References.Look(ref lastUser, "lastUser");
        Scribe_Collections.Look(ref acceptedTypes, "acceptedTypes", LookMode.Def);
    }
}
```

### ExposeData in MapComponent

```csharp
public class MyMapComponent : MapComponent
{
    private Dictionary<IntVec3, float> cellValues;

    public MyMapComponent(Map map) : base(map) { }

    public override void ExposeData()
    {
        base.ExposeData();
        Scribe_Collections.Look(ref cellValues, "cellValues",
            LookMode.Value, LookMode.Value);

        if (Scribe.mode == LoadSaveMode.PostLoadInit)
        {
            cellValues ??= new Dictionary<IntVec3, float>();
        }
    }
}
```

### ModSettings

`ModSettings` extends `IExposable` for mod configuration persistence:

```csharp
public class MyModSettings : ModSettings
{
    public float difficulty = 1.0f;
    public bool enableFeature = true;
    public List<string> blockedDefs = new List<string>();

    public override void ExposeData()
    {
        base.ExposeData();
        Scribe_Values.Look(ref difficulty, "difficulty", 1.0f);
        Scribe_Values.Look(ref enableFeature, "enableFeature", true);
        Scribe_Collections.Look(ref blockedDefs, "blockedDefs", LookMode.Value);
    }
}
```

ModSettings files are stored separately from save files:

```
Config/Mod_<packageId>_MyModSettings.xml
```

## Error Handling

### Common Pitfalls

1. **Label collision**: Two fields with the same `label` in one `ExposeData()` -- silent data loss
2. **Null collections**: Collections may be null after load; always null-check
3. **Missing mode handling**: Not handling `PostLoadInit` when caches need rebuilding
4. **Wrong LookMode**: Using `LookMode.Deep` for spawned Things (should be `Reference`)
5. **Removed Defs**: If a Def is removed between saves, `Scribe_Defs` returns null
6. **Destroyed references**: `Scribe_References` returns null for destroyed/despawned things

### Defensive Pattern

```csharp
public override void ExposeData()
{
    Scribe_Values.Look(ref myInt, "myInt", 0);
    Scribe_References.Look(ref myPawn, "myPawn");
    Scribe_Collections.Look(ref myList, "myList", LookMode.Value);

    if (Scribe.mode == LoadSaveMode.PostLoadInit)
    {
        // Ensure collections are non-null
        myList ??= new List<string>();

        // Handle broken references
        if (myPawn != null && myPawn.Destroyed)
        {
            myPawn = null;
        }

        // Rebuild caches
        RebuildLookupTable();
    }
}
```
