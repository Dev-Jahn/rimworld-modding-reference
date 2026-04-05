# RimWorld Multiplayer API Reference

> Complete API surface documentation for the Multiplayer API (MAPI).
> NuGet package: `RimWorld.MultiplayerAPI` (v0.6).
> Source: https://github.com/rwmt/MultiplayerAPI

## Setup

### NuGet Package

```xml
<!-- In your .csproj -->
<PackageReference Include="RimWorld.MultiplayerAPI" Version="0.6.0" />
```

The API is a **reference-only** assembly. The actual implementation is provided by the Multiplayer mod at runtime via bridge pattern. If the Multiplayer mod is not installed, `MP.enabled` will be `false` and all API calls will be no-ops (via a `Dummy` implementation).

### Initialization Boilerplate

```csharp
using Multiplayer.API;

[StaticConstructorOnStartup]
public static class MyModMPCompat
{
    static MyModMPCompat()
    {
        if (!MP.enabled) return;

        // Auto-scan this assembly for [SyncMethod], [SyncField],
        // [SyncWorker] attributes
        MP.RegisterAll();

        // Or register manually:
        // MP.RegisterSyncMethod(typeof(MyClass), "MyMethod");
    }
}
```

### How the API Connects

The API uses a bridge pattern at initialization:

```csharp
// From MP.cs static constructor
static MP()
{
    var mpAssembly = LoadedModManager.RunningMods
        .SelectMany(m => m.assemblies.loadedAssemblies)
        .FirstOrDefault(a => a.GetName().Name == "Multiplayer");

    if (mpAssembly == null)
    {
        Sync = new Dummy();  // No-op implementation
        return;
    }

    Sync = (IAPI) mpAssembly
        .GetType("Multiplayer.Common.MultiplayerAPIBridge")
        .GetField("Instance")
        .GetValue(null);

    enabled = true;
}
```

This means your mod can safely reference the API without requiring the Multiplayer mod as a hard dependency.

## MP Static Class -- Complete Reference

### Properties

#### MP.enabled

```csharp
public static readonly bool enabled;
```

Returns `true` if the Multiplayer API is initialized (the Multiplayer mod is loaded). This is a compile-time constant after initialization. **Always check this before using any other API method.**

#### MP.IsInMultiplayer

```csharp
public static bool IsInMultiplayer => Sync.IsInMultiplayer;
```

Returns `true` if currently in an active multiplayer session (on both client and host). Use this to conditionally enable/disable multiplayer-specific behavior at runtime.

```csharp
public void Tick()
{
    if (MP.enabled && MP.IsInMultiplayer)
    {
        // Multiplayer-specific code path
    }
    else
    {
        // Single-player code path
    }
}
```

#### MP.IsHosting

```csharp
public static bool IsHosting => Sync.IsHosting;
```

Returns `true` if this client is the host of the multiplayer session.

```csharp
if (MP.enabled && MP.IsHosting)
{
    // Host-only logic (e.g., admin commands)
}
```

#### MP.IsExecutingSyncCommand

```csharp
public static bool IsExecutingSyncCommand => Sync.IsExecutingSyncCommand;
```

Returns `true` if a sync command is currently being executed. During command execution, you are inside the deterministic simulation -- do not perform non-deterministic operations.

#### MP.IsExecutingSyncCommandIssuedBySelf

```csharp
public static bool IsExecutingSyncCommandIssuedBySelf => Sync.IsExecutingSyncCommandIssuedBySelf;
```

Returns `true` if the currently executing sync command was issued by this player. Useful for showing feedback only to the initiating player.

```csharp
[SyncMethod]
public void DoAction()
{
    // Game state changes here (deterministic, all clients)
    ProcessAction();

    // Show feedback only to the player who initiated
    if (!MP.enabled || !MP.IsInMultiplayer ||
        MP.IsExecutingSyncCommandIssuedBySelf)
    {
        Messages.Message("You did the thing!", MessageTypeDefOf.PositiveEvent);
    }
}
```

#### MP.CanUseDevMode

```csharp
public static bool CanUseDevMode => Sync.CanUseDevMode;
```

Returns `true` if the current player is allowed to use dev mode commands in multiplayer. Controlled by server settings (`DevModeScope.Everyone` or `DevModeScope.HostOnly`).

#### MP.InInterface

```csharp
public static bool InInterface => Sync.InInterface;
```

Returns `true` roughly when not executing code deterministically on all clients. True in `OnGUI`, false during ticking and command execution. This is the property that determines whether sync interception is active.

**Conditions for `true`:**
- Multiplayer mod is enabled
- Currently in a multiplayer game
- Not currently ticking
- Not running sync commands
- Not reloading
- `ProgramState` is `Playing`
- No `LongEventHandler` active

#### MP.PlayerName

```csharp
public static string PlayerName => Sync.PlayerName;
```

Returns the local player's display name.

#### MP.RealPlayerFaction

```csharp
public static Faction RealPlayerFaction => Sync.RealPlayerFaction;
```

The actual faction of the player, irrespective of any faction context set for multifaction games. In single-player, returns `Faction.OfPlayer`.

### Registration Methods

#### MP.RegisterAll()

```csharp
public static void RegisterAll();
public static void RegisterAll(Assembly assembly);
```

Scans the specified assembly (or the calling assembly) for `[SyncMethod]`, `[SyncField]`, `[SyncWorker]`, and other MPAPI attributes and registers them automatically.

```csharp
// Scan calling assembly
MP.RegisterAll();

// Scan a specific assembly
MP.RegisterAll(typeof(MyOtherClass).Assembly);
```

#### MP.RegisterSyncMethod()

```csharp
public static ISyncMethod RegisterSyncMethod(Type type,
    string methodOrPropertyName, SyncType[] argTypes = null);

public static ISyncMethod RegisterSyncMethod(MethodInfo method,
    SyncType[] argTypes = null);
```

Registers a method for synchronization. When any client calls this method during `InInterface`, the call is intercepted, serialized, and broadcast to all clients for deterministic execution.

```csharp
// By type and name
MP.RegisterSyncMethod(typeof(Building_Door), "DoorOpen");

// By MethodInfo with configuration
MP.RegisterSyncMethod(
    typeof(MyType).GetMethod(nameof(MyType.Process))
).SetDebugOnly();

// With explicit argument types (for overloaded methods)
MP.RegisterSyncMethod(typeof(MyClass), "DoAction",
    new SyncType[] { typeof(Pawn), typeof(int) });
```

Returns `ISyncMethod` for further configuration:

```csharp
ISyncMethod syncMethod = MP.RegisterSyncMethod(typeof(MyClass), "Act");
syncMethod
    .SetContext(SyncContext.MapMouseCell)
    .CancelIfAnyArgNull()
    .SetPreInvoke((target, args) => { /* before */ })
    .SetPostInvoke((target, args) => { /* after */ });
```

#### MP.RegisterSyncMethodLambda()

```csharp
public static ISyncMethod RegisterSyncMethodLambda(
    Type parentType,
    string parentMethod,
    int lambdaOrdinal,
    Type[] parentArgs = null,
    ParentMethodType parentParentMethodType = ParentMethodType.Normal);

public static ISyncMethod RegisterSyncMethodLambdaInGetter(
    Type parentType,
    string parentMethod,
    int lambdaOrdinal);
```

Registers a compiler-generated lambda for syncing. Use a decompiler (e.g., dnSpy, ILSpy) to find the lambda ordinal.

```csharp
// Lambda ordinal 3 inside FillTab method
// Corresponds to: <FillTab>b__10_3
MP.RegisterSyncMethodLambda(typeof(ITab_Storage), "FillTab", 3);

// Lambda inside a property getter
MP.RegisterSyncMethodLambdaInGetter(typeof(MyClass), "MyProperty", 0);
```

#### MP.RegisterSyncField()

```csharp
public static ISyncField RegisterSyncField(Type targetType, string memberPath);
public static ISyncField RegisterSyncField(FieldInfo field);
```

Registers a field for synchronization. The field must be watched with `MP.WatchBegin()`/`MP.WatchEnd()`.

```csharp
// By type and field name
MP.RegisterSyncField(typeof(MyComp), "isActive");

// By FieldInfo with configuration
MP.RegisterSyncField(AccessTools.Field(typeof(MyComp), "temperature"))
    .SetBufferChanges();

// Indexed member path (for arrays/lists)
MP.RegisterSyncField(typeof(MyComp), "values/[]");
```

Returns `ISyncField` for configuration:

```csharp
ISyncField field = MP.RegisterSyncField(typeof(MyComp), "value");
field
    .SetBufferChanges()
    .SetHostOnly()
    .PostApply((target, newVal, oldVal) => { /* after sync */ });
```

#### MP.RegisterSyncDelegate()

```csharp
public static ISyncDelegate RegisterSyncDelegate(
    Type type, string nestedType, string method);

public static ISyncDelegate RegisterSyncDelegate(
    Type inType, string nestedType, string methodName,
    string[] fields, Type[] args = null);
```

Registers a delegate/anonymous type for synchronization. Requires decompiling to identify the nested type name.

```csharp
// Simple delegate registration
MP.RegisterSyncDelegate(
    typeof(FloatMenuMakerMap),
    "<>c__DisplayClass18_0",
    "<AddHumanlikeOrders>b__5"
);

// With field capture specification
MP.RegisterSyncDelegate(
    typeof(FloatMenuMakerMap),
    "<>c__DisplayClass18_0",
    "<AddHumanlikeOrders>b__5",
    new[] { "pawn", "target" }
);
```

#### MP.RegisterSyncDelegateLambda()

```csharp
public static ISyncDelegate RegisterSyncDelegateLambda(
    Type parentType, string parentMethod, int lambdaOrdinal,
    Type[] parentArgs = null,
    ParentMethodType parentParentMethodType = ParentMethodType.Normal);

public static ISyncDelegate RegisterSyncDelegateLambdaInGetter(
    Type parentType, string parentMethod, int lambdaOrdinal);

public static ISyncDelegate RegisterSyncDelegateLocalFunc(
    Type parentType, string parentMethod, string localFuncName,
    Type[] parentArgs = null);
```

Lambda/local function delegate registration:

```csharp
// Lambda in a method
MP.RegisterSyncDelegateLambda(typeof(MyDialog), "DoWindowContents", 2);

// Lambda in a getter
MP.RegisterSyncDelegateLambdaInGetter(typeof(MyClass), "Options", 0);

// Local function: <DoWindowContents>g__Start|10
MP.RegisterSyncDelegateLocalFunc(
    typeof(MyDialog), "DoWindowContents", "Start"
);
```

#### MP.RegisterSyncWorker<T>()

```csharp
public static void RegisterSyncWorker<T>(
    SyncWorkerDelegate<T> syncWorkerDelegate,
    Type targetType = null,
    bool isImplicit = false,
    bool shouldConstruct = false);
```

Registers a custom serialization handler for type `T`.

```csharp
// Simple type with constructor
MP.RegisterSyncWorker<MyData>((sync, ref MyData obj) =>
{
    if (sync.isWriting)
    {
        sync.Write(obj.id);
        sync.Write(obj.name);
    }
    else
    {
        int id = sync.Read<int>();
        string name = sync.Read<string>();
        obj = new MyData(id, name);
    }
});

// With shouldConstruct (uses parameterless constructor)
MP.RegisterSyncWorker<MySimpleData>((sync, ref MySimpleData obj) =>
{
    sync.Bind(ref obj.x);
    sync.Bind(ref obj.y);
}, shouldConstruct: true);

// Implicit (handles all subclasses)
MP.RegisterSyncWorker<BaseType>((sync, ref BaseType obj) =>
{
    sync.Bind(ref obj.baseField);
}, isImplicit: true);
```

### Field Watching Methods

#### MP.WatchBegin() / MP.WatchEnd()

```csharp
public static void WatchBegin();
public static void WatchEnd();
```

Bracket field watching. `WatchBegin()` starts a synchronization stack; `WatchEnd()` ends it and sends any detected changes.

```csharp
// Typical usage in a Harmony patch on a UI method
[HarmonyPrefix]
static void Prefix(MyComp __instance)
{
    if (!MP.enabled) return;
    MP.WatchBegin();
    MP.Watch(__instance, nameof(MyComp.myField));
}

[HarmonyPostfix]
static void Postfix()
{
    if (!MP.enabled) return;
    MP.WatchEnd();
}
```

#### MP.Watch()

```csharp
// Watch by instance and field name
public static void Watch(object target, string fieldName,
    object index = null);

// Watch by type (for static fields)
public static void Watch(Type type, string fieldName,
    object index = null);

// Watch by member path
public static void Watch(string memberPath, object target = null,
    object index = null);
```

Monitor a specific field for changes within a `WatchBegin`/`WatchEnd` block.

```csharp
MP.WatchBegin();

// Instance field
MP.Watch(myComp, nameof(MyComp.isActive));

// Static field
MP.Watch(typeof(MySettings), nameof(MySettings.globalValue));

// Indexed field
MP.Watch(myComp, "values/[]", index: 3);

// Then the UI code runs and may change the field...
myComp.isActive = GUILayout.Toggle(myComp.isActive, "Active");

MP.WatchEnd();  // If isActive changed, sync to all clients
```

### Dialog and Letter Methods

#### MP.RegisterSyncDialogNodeTree()

```csharp
public static void RegisterSyncDialogNodeTree(
    Type type, string methodOrPropertyName,
    SyncType[] argTypes = null);

public static void RegisterSyncDialogNodeTree(MethodInfo method);
```

Registers a method that opens a `Dialog_NodeTree`. Player option choices will be synced.

```csharp
MP.RegisterSyncDialogNodeTree(typeof(MyClass), "ShowDialog");
```

#### MP.RegisterDefaultLetterChoice()

```csharp
public static void RegisterDefaultLetterChoice(
    MethodInfo method, Type letterType = null);
```

In multiplayer, choice letters don't pause the game. Instead, they use a default choice when expiring. Register the method called when a letter expires.

```csharp
MP.RegisterDefaultLetterChoice(
    typeof(MyLetter).GetMethod("DefaultChoice")
);
```

### Utility Methods

#### MP.GetThingById()

```csharp
public static Thing GetThingById(int id);
public static bool TryGetThingById(int id, out Thing value);
```

Retrieve a `Thing` by its `thingIDNumber`. Useful for reconstructing references from serialized IDs.

#### MP.GetPlayers() / MP.GetPlayerById()

```csharp
public static IReadOnlyList<IPlayerInfo> GetPlayers();
public static IPlayerInfo GetPlayerById(int id);
```

Access player information:

```csharp
public interface IPlayerInfo
{
    int Id { get; }
    string Username { get; }
    int Latency { get; }
    PlayerType Type { get; }    // Player, Arbiter
    PlayerStatus Status { get; } // Playing, Simulating, Desynced
    Color Color { get; }
    int TicksBehind { get; }
    Faction Faction { get; }
}
```

#### MP.SetThingFilterContext()

```csharp
public static void SetThingFilterContext(ThingFilterContext context);
```

Sets context for ThingFilter UI interactions. Must be set before drawing and cleared afterward. Not reentrant.

```csharp
MP.SetThingFilterContext(myFilterContext);
try
{
    DrawThingFilter(myFilter);
}
finally
{
    MP.SetThingFilterContext(null);
}
```

### Session Methods

#### MP.GetGlobalSessionManager() / MP.GetLocalSessionManager()

```csharp
public static ISessionManager GetGlobalSessionManager();
public static ISessionManager GetLocalSessionManager(Map map);
```

Retrieve session managers for managing blocking dialogs and sessions.

#### MP.SetCurrentSessionWithTransferables()

```csharp
public static void SetCurrentSessionWithTransferables(
    ISessionWithTransferables session);
```

Set the active session with transferables for syncing. Must be set before operating on transferables and unset afterward in a try/finally block.

```csharp
try
{
    MP.SetCurrentSessionWithTransferables(mySession);
    OperateOnTransferables();
}
finally
{
    MP.SetCurrentSessionWithTransferables(null);
}
```

### Pause Lock (Deprecated)

```csharp
[Obsolete("Use Session instead.")]
public static void RegisterPauseLock(PauseLockDelegate pauseLock);
```

Registers a delegate to force-pause the game. Replaced by the Session system -- use `Session.IsCurrentlyPausing()` instead.

## API Versioning

- Current API version: `"0.6"`
- Protocol version: `52` (internal, changes with incompatible updates)
- NuGet package: `RimWorld.MultiplayerAPI 0.6.0`

The API is designed for forward compatibility. Check `MP.enabled` at startup and use `MP.API` to verify version if needed.

## ParentMethodType Enum

```csharp
public enum ParentMethodType
{
    Normal,  // Standard method
    Getter,  // Property getter
    Setter,  // Property setter
}
```

Used with `RegisterSyncMethodLambda` and `RegisterSyncDelegateLambda` to specify the parent method type.

## Exception Types

### UninitializedAPI

Thrown when the API is used without the Multiplayer mod being loaded. Always check `MP.enabled` first.

### SerializationException

Thrown when a type lacks a configured SyncWorker for network transmission. Register a SyncWorker for the type.

## Complete Usage Example

```csharp
using Multiplayer.API;
using RimWorld;
using Verse;

[StaticConstructorOnStartup]
public static class MyModMPCompat
{
    static MyModMPCompat()
    {
        if (!MP.enabled) return;
        MP.RegisterAll();

        // Manual registrations for vanilla patches
        MP.RegisterSyncMethod(typeof(Building_Bed), "Medical_set");

        // SyncWorker for custom type
        MP.RegisterSyncWorker<MyCustomRef>((sync, ref MyCustomRef obj) =>
        {
            if (sync.isWriting)
            {
                sync.Write(obj.Parent);
                sync.Write(obj.Index);
            }
            else
            {
                var parent = sync.Read<ThingComp>();
                var index = sync.Read<int>();
                obj = new MyCustomRef(parent, index);
            }
        });
    }
}

public class MyThingComp : ThingComp
{
    [SyncField]
    public bool isActive;

    [SyncField(bufferChanges = true)]
    public float intensity = 1.0f;

    [SyncMethod]
    public void Activate()
    {
        isActive = true;
        // This runs on all clients
    }

    [SyncMethod]
    public void SetIntensity(float value)
    {
        intensity = Mathf.Clamp(value, 0f, 2f);
    }

    public override IEnumerable<Gizmo> CompGetGizmosExtra()
    {
        yield return new Command_Toggle
        {
            defaultLabel = "Toggle",
            isActive = () => isActive,
            toggleAction = Activate
        };
    }
}

[SyncWorker(shouldConstruct = true)]
public static void SyncMyCustomRef(SyncWorker sync, ref MyCustomRef obj)
{
    sync.Bind(ref obj.parentComp);
    sync.Bind(ref obj.dataIndex);
}
```

## Sources

- [MultiplayerAPI GitHub Repository](https://github.com/rwmt/MultiplayerAPI)
- [MultiplayerAPI Wiki](https://github.com/rwmt/MultiplayerAPI/wiki/)
- [MAPI Documentation (HackMD)](https://hackmd.io/@rimworldmultiplayer/dev-mapi)
- [Detailed Documentation (HackMD)](https://hackmd.io/@rimworldmultiplayer/dev-detailed)
- [NuGet: RimWorld.MultiplayerAPI](https://www.nuget.org/packages/RimWorld.MultiplayerAPI)
