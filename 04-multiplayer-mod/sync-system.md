# RimWorld Multiplayer Sync System

> Comprehensive reference for the synchronization system in rwmt/Multiplayer.
> Covers SyncMethod, SyncField, SyncWorker, SyncDelegate, SyncContext, and related subsystems.

## Overview

The sync system is the primary mechanism by which the Multiplayer mod captures player actions and replays them deterministically on all clients. It provides three core synchronization mechanisms:

1. **SyncMethod** -- Intercept and replicate method calls
2. **SyncField** -- Monitor and synchronize field value changes
3. **SyncDelegate** -- Capture and replicate lambda/delegate invocations

Each mechanism converts a local action into a serialized command that is broadcast to all clients for deterministic execution.

## How Sync Transforms Actions into Commands

```
Local Player Action (e.g., clicks button in UI)
  │
  ├─ Is Multiplayer.ShouldSync true?
  │   └─ No → Execute locally, no sync
  │   └─ Yes ↓
  │
  ├─ Sync Handler intercepts the call
  │   ├─ Identifies handler by syncId
  │   ├─ Captures context (map, mouse cell, selection)
  │   └─ Serializes arguments via SyncWorkerDictionary
  │
  ├─ Creates byte[] payload
  │   └─ SendSyncCommand(mapId, writer)
  │
  ├─ Client sends Client_Command packet to server
  │
  ├─ Server wraps as ScheduledCommand at current game tick
  │   └─ Broadcasts Server_Command to ALL clients
  │
  └─ Each client deserializes and executes at the scheduled tick
      ├─ Reads syncId → resolves handler
      ├─ Restores context (map, selection, mouse)
      ├─ Deserializes arguments via SyncWorkerDictionary
      └─ Invokes the original method/applies field change
```

## SyncMethod

### Attribute Usage

The simplest way to sync a method. Apply `[SyncMethod]` and the call will be replicated on all clients:

```csharp
using Multiplayer.API;

public class MyBuilding : Building
{
    [SyncMethod]
    public void TogglePower()
    {
        isPowered = !isPowered;
        // This executes on ALL clients when any player calls it
    }

    [SyncMethod(SyncContext.MapMouseCell)]
    public void PlaceAtCursor(ThingDef def)
    {
        // Mouse position is synced via context
    }

    [SyncMethod(debugOnly = true)]
    public void DebugSetHealth(int hp)
    {
        // Only works when dev mode is enabled
    }
}
```

### SyncMethodAttribute Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `context` | `SyncContext` | `None` | Context flags sent with the command |
| `cancelIfAnyArgNull` | `bool` | `false` | Cancel if any argument is null |
| `cancelIfNoSelectedMapObjects` | `bool` | `false` | Cancel if no map objects selected |
| `cancelIfNoSelectedWorldObjects` | `bool` | `false` | Cancel if no world objects selected |
| `debugOnly` | `bool` | `false` | Only sync in debug/dev mode |
| `exposeParameters` | `int[]` | `null` | Parameter indices to serialize via IExposable |

### Manual Registration

When you cannot apply the attribute directly (e.g., patching vanilla or other mod methods):

```csharp
// By type and method name
MP.RegisterSyncMethod(typeof(Building_Door), "DoorOpen");

// With argument types for overloaded methods
MP.RegisterSyncMethod(typeof(MyClass), "DoAction",
    new SyncType[] { typeof(Pawn), typeof(int) });

// By MethodInfo with configuration
MP.RegisterSyncMethod(typeof(MyType).GetMethod(nameof(MyType.MyMethod)))
    .SetDebugOnly()
    .SetContext(SyncContext.CurrentMap)
    .SetPreInvoke((target, args) => Log.Message("Before sync"))
    .SetPostInvoke((target, args) => Log.Message("After sync"));
```

### ISyncMethod Interface

```csharp
public interface ISyncMethod : ISyncCall
{
    // Cancel execution if any argument deserializes to null
    ISyncMethod CancelIfAnyArgNull();

    // Cancel if no map/world objects were selected
    ISyncMethod CancelIfNoSelectedMapObjects();
    ISyncMethod CancelIfNoSelectedWorldObjects();

    // Use IExposable serialization for a parameter by index
    ISyncMethod ExposeParameter(int index);

    // Set context flags
    ISyncMethod SetContext(SyncContext context);

    // Restrict to debug mode
    ISyncMethod SetDebugOnly();

    // Pre/post invocation callbacks
    ISyncMethod SetPreInvoke(Action<object, object[]> action);
    ISyncMethod SetPostInvoke(Action<object, object[]> action);

    // Handler versioning for compatibility
    ISyncMethod SetVersion(int version);
}
```

### Lambda Sync Methods

For syncing compiler-generated lambdas (common in UI code):

```csharp
// Sync a lambda inside a method (need to decompile to find the ordinal)
// Example: <FillTab>b__10_3 would be lambdaOrdinal = 3
MP.RegisterSyncMethodLambda(
    typeof(ITab_Storage),  // Parent type
    "FillTab",             // Parent method
    3                      // Lambda ordinal
);

// Lambda inside a property getter
MP.RegisterSyncMethodLambdaInGetter(
    typeof(MyClass),
    "MyProperty",
    0  // Lambda ordinal
);
```

### Internal Implementation

Internally, `SyncMethod` extends `SyncHandler`:

```csharp
public class SyncMethod : SyncHandler, ISyncMethod
{
    public readonly Type targetType;
    public readonly MethodInfo method;
    public readonly FastInvokeHandler methodDelegate;
    public SyncType[] argTypes;

    public bool DoSync(object target, params object[] args)
    {
        if (!Multiplayer.ShouldSync) return false;

        LoggingByteWriter writer = new LoggingByteWriter();
        MpContext context = writer.MpContext();

        writer.WriteInt32(syncId);
        SyncUtil.WriteContext(this, writer);

        // Serialize target object
        WriteTarget(target, args, SyncObj);

        // Serialize each argument
        for (int i = 0; i < argTypes.Length; i++)
            SyncObj(args[i], argTypes[i], argNames[i]);

        SendSyncCommand(mapId, writer);
        return true;  // Cancel original execution
    }
}
```

## SyncField

### Attribute Usage

Mark fields for synchronized watching. Fields must be explicitly watched between `WatchBegin`/`WatchEnd` calls:

```csharp
using Multiplayer.API;

public class MyComp : ThingComp
{
    [SyncField]
    public bool isActive;

    [SyncField(bufferChanges = true)]
    public float temperature;

    [SyncField(hostOnly = true)]
    public int adminSetting;

    [SyncField(inGameLoop = true)]
    public int tickCounter;
}
```

### SyncFieldAttribute Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `context` | `SyncContext` | `None` | Context flags |
| `cancelIfValueNull` | `bool` | `false` | Cancel if the new value is null |
| `inGameLoop` | `bool` | `false` | Sync during game loop (not just UI) |
| `bufferChanges` | `bool` | `true` | Buffer changes until `WatchEnd()` |
| `debugOnly` | `bool` | `false` | Debug mode only |
| `hostOnly` | `bool` | `false` | Only host can modify |
| `version` | `int` | `0` | Handler version |

### Watching Fields

Fields must be actively watched to detect changes:

```csharp
// In a Harmony patch on a UI drawing method
public static void Prefix(MyComp comp)
{
    // Start watching
    MP.WatchBegin();

    // Watch specific fields
    MP.Watch(comp, nameof(MyComp.isActive));
    MP.Watch(comp, nameof(MyComp.temperature));
}

public static void Postfix()
{
    // End watching -- any changes detected are synced
    MP.WatchEnd();
}
```

### Manual Registration

```csharp
// Register a field by type and name
MP.RegisterSyncField(typeof(MyComp), "isActive");

// Register by FieldInfo with configuration
MP.RegisterSyncField(AccessTools.Field(typeof(MyComp), "temperature"))
    .SetBufferChanges()
    .PostApply((target, value, oldValue) => {
        // Called after the field is set on all clients
    });
```

### ISyncField Interface

```csharp
public interface ISyncField
{
    // Monitor for changes on a target object
    ISyncField Watch(object target = null, object index = null);

    // Manually trigger a sync
    bool DoSync(object target, object value, object index = null);

    // Configuration
    ISyncField SetBufferChanges();
    ISyncField SetHostOnly();
    ISyncField SetDebugOnly();
    ISyncField CancelIfValueNull();
    ISyncField InGameLoop();

    // Callbacks
    ISyncField PreApply(Action<object, object> action);
    ISyncField PostApply(Action<object, object, object> action);

    // Handler versioning
    ISyncField SetVersion(int version);
}
```

### Internal Implementation

```csharp
public class SyncField : SyncHandler, ISyncField
{
    public readonly Type targetType;
    public readonly string memberPath;
    public SyncType fieldType;
    public bool bufferChanges;

    public bool DoSync(object target, object value, object index = null)
    {
        if (!(inGameLoop || Multiplayer.ShouldSync)) return false;

        LoggingByteWriter writer = new LoggingByteWriter();
        writer.WriteInt32(syncId);

        // Serialize target
        if (targetType != null)
            SyncSerialization.WriteSyncObject(writer, target, targetType);

        // Serialize new value
        SyncSerialization.WriteSyncObject(writer, value, fieldType);

        // Serialize index (for arrays/lists)
        if (indexType != null)
            SyncSerialization.WriteSyncObject(writer, index, indexType);

        SendSyncCommand(mapId, writer);
        return true;
    }

    // Receiving side
    public override void Handle(ByteReader data)
    {
        object target = (targetType != null)
            ? SyncSerialization.ReadSyncObject(data, targetType) : null;
        object value = SyncSerialization.ReadSyncObject(data, fieldType);
        object index = (indexType != null)
            ? SyncSerialization.ReadSyncObject(data, indexType) : null;

        preApply?.Invoke(target, value);
        MpReflection.SetValue(target, memberPath, value, index);
        postApply?.Invoke(target, value, index);
    }
}
```

### Buffered Changes

When `bufferChanges = true` (the default), field changes are collected during `WatchBegin()`/`WatchEnd()` and sent as a batch. This prevents spamming the network with individual updates during slider interactions or other rapid UI changes.

`SyncFieldUtil` manages the buffer:
- `bufferedChanges` -- dictionary mapping `SyncField` to pending changes
- `UpdateSync()` -- called from `OnMainThread.Update()` to flush buffers

## SyncDelegate

### Purpose

`SyncDelegate` handles compiler-generated anonymous types (lambdas, closures). These are extremely common in RimWorld's UI code where button callbacks are often inline lambdas that capture local variables.

### Registration

You must decompile the code to identify the nested type and method names:

```csharp
// For a named nested type
MP.RegisterSyncDelegate(
    typeof(FloatMenuMakerMap),  // Containing type
    "<>c__DisplayClass18_0",    // Nested type (from decompiler)
    "<AddHumanlikeOrders>b__5"  // Method name
);

// With specific fields to capture
MP.RegisterSyncDelegate(
    typeof(FloatMenuMakerMap),
    "<>c__DisplayClass18_0",
    "<AddHumanlikeOrders>b__5",
    new[] { "pawn", "target" }  // Fields to sync
);

// Lambda by ordinal (preferred, more readable)
MP.RegisterSyncDelegateLambda(
    typeof(ITab_Storage),   // Parent type
    "FillTab",              // Parent method
    3                       // Lambda ordinal
);

// Lambda inside a property getter
MP.RegisterSyncDelegateLambdaInGetter(
    typeof(MyClass), "MyProperty", 0
);

// Local function
MP.RegisterSyncDelegateLocalFunc(
    typeof(MyClass),
    "DoWindowContents",
    "Start"  // Local function name: <DoWindowContents>g__Start|10
);
```

### ISyncDelegate Interface

```csharp
public interface ISyncDelegate
{
    // Set context flags
    ISyncDelegate SetContext(SyncContext context);

    // Debug mode only
    ISyncDelegate SetDebugOnly();

    // Cancel if no objects selected
    ISyncDelegate CancelIfNoSelectedObjects();

    // Remove null entries from list fields after deserialization
    ISyncDelegate RemoveNullsFromLists(params string[] listFields);

    // Pre/post invocation callbacks
    ISyncDelegate SetPreInvoke(Action<object, object[]> action);
    ISyncDelegate SetPostInvoke(Action<object, object[]> action);

    // Handler versioning
    ISyncDelegate SetVersion(int version);
}
```

### Internal Implementation

`SyncDelegate` extends `SyncMethod` and adds field capturing:

```csharp
public class SyncDelegate : SyncMethod, ISyncDelegate
{
    public const string DelegateThis = "<>4__this";

    private string[] fieldPaths;       // Paths to captured fields
    private Type[] fieldTypes;         // Types of captured fields
    private SyncTransformer[] fieldTransformers;

    protected override void WriteTarget(object target, object[] args,
        SyncMethodWriter writer)
    {
        // Serialize each captured field from the closure
        for (int i = 0; i < fieldPaths.Length; i++)
        {
            var val = target.GetPropertyOrField(fieldPaths[i]);
            if (!fieldTypes[i].IsCompilerGenerated())
                writer(val, fieldTypes[i], fieldPaths[i]);
        }
    }
}
```

## SyncWorker System (Custom Serialization)

### Purpose

SyncWorkers teach the API how to serialize/deserialize custom types for transmission over the network. Any type used as a SyncMethod argument, SyncField value, or SyncDelegate captured field needs a SyncWorker.

### Built-in Type Support

The mod includes SyncWorkers for:
- All C# primitives (bool, byte, int, float, string, etc.)
- RimWorld core types (Thing, Pawn, Map, Faction, Def, ThingComp, etc.)
- DLC types
- Common .NET types (arrays, lists, dictionaries)

### Attribute-Based SyncWorker

```csharp
using Multiplayer.API;

// Simple: shouldConstruct provides a pre-constructed instance
[SyncWorker(shouldConstruct = true)]
static void SyncMyData(SyncWorker sync, ref MyData data)
{
    sync.Bind(ref data.name);
    sync.Bind(ref data.value);
    sync.Bind(ref data.position);
}

// Manual construction (when no parameterless constructor exists)
[SyncWorker]
static void SyncMyComplexType(SyncWorker sync, ref MyComplexType inst)
{
    if (sync.isWriting)
    {
        // Sending: write the fields needed to reconstruct
        sync.Write(inst.parent);
        sync.Write(inst.id);
    }
    else
    {
        // Receiving: reconstruct the object
        var parent = sync.Read<ThingComp>();
        var id = sync.Read<int>();
        inst = parent.GetDataById(id);
    }

    // Bind common fields either way
    sync.Bind(ref inst.extraData);
}

// Implicit: handles this type AND all subclasses
[SyncWorker(isImplicit = true)]
static void SyncBaseClass(SyncWorker sync, ref BaseClass inst)
{
    sync.Bind(ref inst.sharedField);
}
```

### SyncWorkerAttribute Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `isImplicit` | `bool` | `false` | Handle subclasses too |
| `shouldConstruct` | `bool` | `false` | Construct object before reading |

### Manual Registration

```csharp
MP.RegisterSyncWorker<MyType>(SyncMyType, isImplicit: false,
    shouldConstruct: false);

static void SyncMyType(SyncWorker sync, ref MyType obj)
{
    if (sync.isWriting)
        sync.Write(obj.Id);
    else
        obj = MyTypeRegistry.Get(sync.Read<int>());
}
```

### SyncWorker Class

The abstract `SyncWorker` class provides these methods:

```csharp
public abstract class SyncWorker
{
    // True when serializing (sending), false when deserializing (receiving)
    public bool isWriting;

    // Bind: read or write depending on isWriting
    public abstract void Bind<T>(ref T obj);
    public abstract void Bind(ref byte obj);
    public abstract void Bind(ref sbyte obj);
    public abstract void Bind(ref short obj);
    public abstract void Bind(ref int obj);
    public abstract void Bind(ref long obj);
    public abstract void Bind(ref float obj);
    public abstract void Bind(ref double obj);
    public abstract void Bind(ref bool obj);
    public abstract void Bind(ref string obj);

    // BindType: serialize a System.Type reference
    public abstract void BindType<T>(ref Type type);

    // Explicit read/write (for asymmetric serialization)
    public abstract T Read<T>();
    public abstract void Write<T>(T obj);
}
```

### ISynchronizable Interface

Types can implement `ISynchronizable` for self-describing serialization:

```csharp
public interface ISynchronizable
{
    void Sync(SyncWorker sync);
}

// Example implementation
public class MyNetData : ISynchronizable
{
    public int x, y, z;
    public string label;

    public void Sync(SyncWorker sync)
    {
        sync.Bind(ref x);
        sync.Bind(ref y);
        sync.Bind(ref z);
        sync.Bind(ref label);
    }
}
```

**Important:** `ISynchronizable` requires a default parameterless constructor unless a custom SyncWorker is also provided.

## SyncContext Enum

Context flags control what environmental data is transmitted alongside sync commands:

```csharp
[Flags]
public enum SyncContext
{
    None = 0,
    MapMouseCell = 1,     // Emulates mouse position on map
    MapSelected = 2,      // Captures selected map objects
    WorldSelected = 4,    // Captures selected world objects
    QueueOrder_Down = 8,  // Emulates KeyBindingDefOf.QueueOrder
    CurrentMap = 16,      // Includes current map reference
}
```

### When to Use Context Flags

| Flag | Use Case |
|------|----------|
| `MapMouseCell` | Placement actions, targeting, cell-dependent operations |
| `MapSelected` | Operations on currently selected pawns/things |
| `WorldSelected` | World map selection-dependent operations |
| `QueueOrder_Down` | Job queuing (shift-click behavior) |
| `CurrentMap` | When the method needs to know which map the player was viewing |

### Example

```csharp
[SyncMethod(SyncContext.MapMouseCell | SyncContext.MapSelected)]
public void OrderAttack(Pawn target)
{
    // Mouse position and selected objects are restored on remote clients
    // before this method executes
}
```

## SyncType and Type Serialization

### SyncType

`SyncType` wraps a `System.Type` with additional metadata for serialization:

```csharp
public struct SyncType
{
    public Type type;
    public bool expose;      // Use IExposable serialization
    public bool contextMap;  // This type provides map context
}
```

### Serialization Pipeline

```
SyncSerialization.WriteSyncObject(writer, obj, syncType)
  → Multiplayer.serialization.WriteSyncObject(...)
    → SyncWorkerDictionary lookup by type
      → Found: use registered SyncWorker
      → Not found: try ISynchronizable
      → Not found: try IExposable (if expose flag)
      → Not found: throw SerializationException
```

### Type Resolution Dictionaries

The mod maintains multiple serialization dictionaries:

| Class | File | Purpose |
|-------|------|---------|
| `SyncDictRimWorld` | `Dict/SyncDictRimWorld.cs` | Core game types |
| `SyncDictDlc` | `Dict/SyncDictDlc.cs` | DLC-specific types |
| `SyncDictMisc` | `Dict/SyncDictMisc.cs` | Misc types |
| `SyncDictMultiplayer` | `Dict/SyncDictMultiplayer.cs` | MP mod's own types |

## Handler Registration and Discovery

### Automatic Registration (MP.RegisterAll)

`MP.RegisterAll()` scans the calling assembly for sync attributes:

```csharp
[StaticConstructorOnStartup]
public static class MyModMPCompat
{
    static MyModMPCompat()
    {
        if (!MP.enabled) return;

        // Scans this assembly for [SyncMethod], [SyncField],
        // [SyncWorker] attributes and registers them all
        MP.RegisterAll();
    }
}
```

### Handler ID Assignment

Handlers are stored in `Sync.handlers` list and assigned sequential IDs:

```csharp
public static class Sync
{
    public static List<SyncHandler> handlers = new();

    // For methods patched with Harmony
    public static Dictionary<MethodBase, int> methodBaseToInternalId = new();
    public static List<ISyncCall> internalIdToSyncMethod = new();

    public static void PostInitHandlers()
    {
        handlers.SortStable((a, b) => a.version.CompareTo(b.version));
        for (int i = 0; i < handlers.Count; i++)
            handlers[i].syncId = i;
    }
}
```

The `syncId` is written as the first field in every sync command, allowing the receiving side to look up the correct handler.

## Pre/Post Sync Callbacks

### SyncMethod Callbacks

```csharp
MP.RegisterSyncMethod(typeof(MyClass), "DoAction")
    .SetPreInvoke((target, args) =>
    {
        // Called BEFORE the method executes on each client
        // Useful for setup or validation
    })
    .SetPostInvoke((target, args) =>
    {
        // Called AFTER the method executes on each client
        // Useful for cleanup or side effects
    });
```

### SyncField Callbacks

```csharp
MP.RegisterSyncField(typeof(MyComp), "value")
    .PreApply((target, newValue) =>
    {
        // Called before the field is set
    })
    .PostApply((target, newValue, oldValue) =>
    {
        // Called after the field is set
    });
```

## SyncTransformer

`SyncTransformer` enables transforming values before serialization:

```csharp
public class SyncTransformer
{
    public Type networkType;     // Type sent over the wire
    public Delegate writer;      // Transform object → networkType
    public Delegate reader;      // Transform networkType → object
}
```

This allows syncing complex objects by converting them to simpler, serializable representations.

## Common Patterns for Mod Compatibility

### Pattern 1: Sync a Gizmo Button

```csharp
[StaticConstructorOnStartup]
public static class MPCompat
{
    static MPCompat()
    {
        if (!MP.enabled) return;
        MP.RegisterAll();
    }
}

public class MyComp : ThingComp
{
    private bool isActive;

    [SyncMethod]
    public void ToggleActive()
    {
        isActive = !isActive;
    }

    public override IEnumerable<Gizmo> CompGetGizmosExtra()
    {
        yield return new Command_Toggle
        {
            defaultLabel = "Toggle",
            isActive = () => isActive,
            toggleAction = ToggleActive  // This method is synced
        };
    }
}
```

### Pattern 2: Sync a Settings Slider

```csharp
[SyncField(bufferChanges = true)]
public float mySliderValue;

// In the UI drawing code (needs Harmony prefix/postfix)
static void Prefix(MyComp comp)
{
    MP.WatchBegin();
    MP.Watch(comp, nameof(MyComp.mySliderValue));
}

static void Postfix()
{
    MP.WatchEnd();
}
```

### Pattern 3: Sync a Dialog Option

```csharp
// Register the delegate that creates the dialog
MP.RegisterSyncDelegate(
    typeof(FloatMenuMakerMap),
    "<>c__DisplayClass5_0",
    "<AddJobGiverWorkOrders>b__0"
);
```

## Sources

- [MultiplayerAPI GitHub](https://github.com/rwmt/MultiplayerAPI)
- [MultiplayerAPI Wiki](https://github.com/rwmt/MultiplayerAPI/wiki/)
- [HackMD Detailed Documentation](https://hackmd.io/@rimworldmultiplayer/dev-detailed)
- [HackMD MAPI Documentation](https://hackmd.io/@rimworldmultiplayer/dev-mapi)
- [rwmt/Multiplayer Source](https://github.com/rwmt/Multiplayer/tree/master/Source/Client/Syncing)
