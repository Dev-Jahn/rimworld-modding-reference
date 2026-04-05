# Multiplayer Compatibility Guide

This guide covers the process of making a RimWorld mod compatible with the Multiplayer mod by Zetrith (rwmt). It is written primarily for RimTalk but applies generally to any mod that uses Harmony patches, background tasks, or UI interactions.

---

## 1. Understanding the Multiplayer Architecture

The Multiplayer mod uses a **deterministic lockstep** model:

- One player acts as the **host**, running both a `MultiplayerServer` and a local `ClientConnection`.
- Other players connect as **clients** via `ClientConnection`.
- All gameplay actions are serialized into **commands**, broadcast to every client, and executed at a specific game tick.
- Every client must produce **identical game state** after processing the same sequence of commands.

If any client's state diverges -- even by a single bit of random state or a single field value -- a **desync** occurs.

### What runs where

| Context | Runs on | Deterministic? |
|---|---|---|
| `TickManager.DoSingleTick` (simulation) | All clients | Yes -- must be identical |
| UI rendering (`DoWindowContents`, `OnGUI`) | Local client only | No -- purely local |
| `GameComponentUpdate` / `Update()` | Local client only | No -- frame-rate dependent |
| SyncMethod execution (command phase) | All clients, during tick | Yes |

---

## 2. The Multiplayer API (MAPI)

### NuGet Package

The official NuGet package is `RimWorld.MultiplayerAPI`. Add it to your `.csproj`:

```xml
<ItemGroup>
  <PackageReference Include="RimWorld.MultiplayerAPI" Version="0.5.*" />
</ItemGroup>
```

This is a **reference-only** assembly. It ships as part of the Multiplayer mod itself; you do not bundle it with your mod. Players who do not have the Multiplayer mod installed will never load your MP-specific code paths (see soft dependency pattern below).

### Assembly Reference Alternative

If you prefer a local DLL reference instead of NuGet:

```xml
<ItemGroup Condition="'$(EnableMultiplayer)' == 'true'">
  <Reference Include="0MultiplayerAPI">
    <HintPath>Libs\0MultiplayerAPI.dll</HintPath>
    <Private>false</Private>
  </Reference>
</ItemGroup>
```

---

## 3. Soft Dependency Pattern

A soft dependency ensures your mod works when the Multiplayer mod is not installed. There are two common approaches.

### Approach A: Conditional Compilation (Recommended for RimTalk)

Define a compilation constant and guard all MP-specific code:

```xml
<!-- In .csproj -->
<PropertyGroup Condition="'$(EnableMultiplayer)' == 'true'">
  <DefineConstants>$(DefineConstants);MULTIPLAYER</DefineConstants>
</PropertyGroup>
```

Then in source code:

```csharp
#if MULTIPLAYER
using Multiplayer.API;
#endif

public static class MyMod
{
    public static bool IsMultiplayer
    {
        get
        {
#if MULTIPLAYER
            try { return MP.enabled; }
            catch { return false; }
#else
            return false;
#endif
        }
    }
}
```

Build two DLLs or use a single build with the constant always defined (if you accept the hard reference to the API assembly).

### Approach B: Runtime Assembly Detection

Check at runtime whether the MP assembly is loaded:

```csharp
public static bool IsMultiplayerLoaded()
{
    return AppDomain.CurrentDomain.GetAssemblies()
        .Any(a => a.GetName().Name == "Multiplayer");
}
```

This avoids any compile-time dependency but makes it harder to use MP API attributes directly.

### Approach C: Hybrid (What RimTalk Uses)

RimTalk uses conditional compilation (`#if MULTIPLAYER`) for all MP code but wraps the initial `MP.enabled` check in a try-catch to handle edge cases where the assembly reference exists but the mod is not active:

```csharp
public static bool CheckMPActive()
{
    try { return MP.enabled; }
    catch { return false; }
}
```

---

## 4. Initialization Boilerplate

The standard pattern uses `[StaticConstructorOnStartup]` to register sync attributes:

```csharp
#if MULTIPLAYER
using Multiplayer.API;
using Verse;

namespace MyMod.Multiplayer;

[StaticConstructorOnStartup]
public static class MultiplayerInit
{
    static MultiplayerInit()
    {
        if (!MP.enabled) return;
        MP.RegisterAll();  // Auto-registers [SyncMethod], [SyncField], [SyncWorker]
    }
}
#endif
```

`MP.RegisterAll()` scans the calling assembly for all `[SyncMethod]`, `[SyncField]`, and `[SyncWorker]` attributes and registers them. This is analogous to Harmony's `PatchAll()`.

For manual registration (when you cannot use attributes, e.g., patching third-party types):

```csharp
// Register a specific method
MP.RegisterSyncMethod(typeof(MyClass), nameof(MyClass.MyMethod));

// Register a sync delegate (anonymous method / lambda)
MP.RegisterSyncDelegate(
    typeof(OuterClass),
    "<>c__DisplayClass5_0",  // Compiler-generated nested type
    "<DoSomething>b__1"       // Compiler-generated method
);

// Register a sync field
ISyncField field = MP.RegisterSyncField(typeof(MyClass), nameof(MyClass.myField));
field.SetBufferChanges();  // Buffer until WatchEnd
```

---

## 5. The Three Sync Primitives

### SyncMethod

Marks a method so that when any client calls it, the call is serialized, sent to the server, and replayed on ALL clients during the command phase of the next tick.

```csharp
[SyncMethod]
public static void DoAction(int pawnId, string text)
{
    // This executes identically on every client
    Pawn pawn = FindPawnById(pawnId);
    // ... deterministic logic only
}
```

Key rules:
- Parameters must be serializable by the MP API (primitives, strings, RimWorld types like `Pawn`, `Thing`, `Map`).
- Custom types require a `[SyncWorker]`.
- The method body must be **fully deterministic**.
- Instance methods sync on the instance as well (the instance itself must be syncable).

Configuration options via `ISyncMethod`:
- `CancelIfAnyArgNull()` -- skip if any parameter is null.
- `SetContext(SyncContext.CurrentMap)` -- attach current map info.
- `SetDebugOnly()` -- only sync in debug mode.
- `ExposeParameter(int index)` -- use `IExposable` serialization for complex parameters.

### SyncField

Monitors a field for changes and synchronizes the new value to all clients.

```csharp
public class MySettings
{
    [SyncField]
    public float weight;
}
```

Usage with Watch pattern:

```csharp
if (MP.IsInMultiplayer)
    MP.WatchBegin();

// UI code that might change the field
instance.weight = GUI.HorizontalSlider(rect, instance.weight, 0f, 10f);

if (MP.IsInMultiplayer)
    MP.WatchEnd();
```

Configuration options via `ISyncField`:
- `SetBufferChanges()` -- defer sync until `WatchEnd()`.
- `CancelIfValueNull()` -- skip if new value is null.
- `SetHostOnly()` -- only the host can change this.
- `InGameLoop()` -- sync during game loop rather than UI.
- `PreApply(action)` / `PostApply(action)` -- callbacks.

### SyncDelegate

Synchronizes delegate/lambda invocations (common in gizmos and float menus):

```csharp
// Manual registration for a lambda in Command_Action.action
MP.RegisterSyncDelegate(
    typeof(MyGizmoPatch),
    "<>c__DisplayClass0_0",
    "<Postfix>b__0"
);
```

This is used when a UI action (button press, menu selection) needs to execute on all clients, but the action is defined as an anonymous method that the MP API cannot automatically discover.

---

## 6. SyncWorkers for Custom Types

When a `[SyncMethod]` parameter or a `[SyncField]` value uses a custom type, you must tell the MP API how to serialize/deserialize it:

```csharp
[SyncWorker]
public static void SyncMyType(SyncWorker sync, ref MyType obj)
{
    if (sync.isWriting)
    {
        sync.Write(obj.PawnId);
        sync.Write(obj.Text);
    }
    else
    {
        int pawnId = sync.Read<int>();
        string text = sync.Read<string>();
        obj = new MyType(pawnId, text);
    }
}
```

For simple types where you can construct first and bind fields:

```csharp
[SyncWorker(shouldConstruct = true)]
public static void SyncMySimpleType(SyncWorker sync, ref MySimpleType obj)
{
    sync.Bind(ref obj.fieldA);
    sync.Bind(ref obj.fieldB);
}
```

Types that implement `ISynchronizable` can handle their own sync:

```csharp
public class MySyncable : ISynchronizable
{
    public int Value;

    public void Sync(SyncWorker sync)
    {
        sync.Bind(ref Value);
    }
}
```

### Pre-handled Types

The MP mod already knows how to sync most RimWorld types:
- `Thing`, `Pawn`, `Map`, `World`, `Faction`
- `ThingComp` subclasses (sent by reference via parent Thing)
- `Def` subclasses
- Primitives, strings, enums
- `IExposable` objects (via XML serialization)

---

## 7. Key MP API Properties

| Property | Description |
|---|---|
| `MP.enabled` | True if the Multiplayer API is initialized (mod is loaded) |
| `MP.IsInMultiplayer` | True if currently in a multiplayer session |
| `MP.IsHosting` | True if the local player is the host |
| `MP.PlayerName` | The local player's name |

### Derived Checks (RimTalk pattern)

```csharp
public static bool IsMultiplayer => MP.enabled;
public static bool IsHost => !MP.enabled || MP.IsHosting;
public static bool IsClient => MP.enabled && !MP.IsHosting;
```

---

## 8. Host-Only vs All-Client Code

A critical architectural decision is which code runs on all clients vs. only on the host.

### Code That Must Run on ALL Clients (Deterministic)
- `TickManager.DoSingleTick` postfix patches
- Cache refresh / hediff creation
- Interaction creation (PlayLogEntry, thoughts, memories)
- Anything that modifies game state (`Pawn`, `Map`, `Thing`, etc.)

### Code That Should Run ONLY on the Host
- API calls (LLM requests, network I/O)
- Pawn selection for talk generation (non-deterministic weighted random)
- Reading local settings for generation decisions
- Debug logging of API responses

### Guard Pattern

```csharp
// In a tick patch:
#if MULTIPLAYER
if (MultiplayerBridge.IsClient) return;
#endif
// ... host-only AI generation code
```

---

## 9. The Sync Command Flow for UI Actions

When a player clicks a button that should affect all clients:

```
Player clicks button (local UI)
  --> SyncMethod is called locally
  --> MP API intercepts the call
  --> Serializes method + arguments into a command packet
  --> Sends to server
  --> Server broadcasts to ALL clients
  --> All clients execute the method at the same tick
  --> Game state is modified identically everywhere
```

This means the `[SyncMethod]` body must never:
- Access UI state (screen position, selected objects, etc.)
- Use `System.Random` or `DateTime.Now`
- Read local files
- Make network calls
- Access anything that differs between clients

---

## 10. Testing Multiplayer Compatibility

1. **Local testing**: Run two instances of RimWorld on the same machine. Host from one, connect from the other via localhost.
2. **Desync detection**: The MP mod automatically detects desyncs and generates reports in `MpDesyncs/` folder.
3. **Watch for**: Errors in the log mentioning "No writer for type", "SyncWorker", or "desync".
4. **Incremental approach**: Start by making UI interactions safe, then address tick-level determinism, then handle edge cases.

---

## References

- [Multiplayer API Wiki](https://github.com/rwmt/MultiplayerAPI/wiki/)
- [MAPI Documentation (HackMD)](https://hackmd.io/@rimworldmultiplayer/dev-mapi)
- [Detailed API Documentation (HackMD)](https://hackmd.io/@rimworldmultiplayer/dev-detailed)
- [Multiplayer Compatibility Project](https://github.com/rwmt/Multiplayer-Compatibility)
- [Multiplayer Source Code](https://github.com/rwmt/Multiplayer)
