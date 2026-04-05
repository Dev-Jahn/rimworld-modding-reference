# RimWorld Multiplayer Mod Architecture

> Reference document for Zetrith's Multiplayer mod (rwmt/Multiplayer).
> Based on source code analysis of the master branch and official documentation.

## Overview

The RimWorld Multiplayer mod transforms the single-player colony simulation into a cooperative multiplayer experience. It uses a **deterministic lockstep** architecture -- a common approach in RTS games -- where all clients execute the same simulation independently, kept in sync by sharing only player inputs (commands) rather than the full game state.

Repository: https://github.com/rwmt/Multiplayer
Networking library: LiteNetLib (UDP) + Steam P2P
Patching framework: Harmony v2

## Host/Client Model

The mod implements a **client-server architecture** where one player acts as the host:

```
┌──────────────────────────────────────────────────────────┐
│                     HOST MACHINE                         │
│  ┌─────────────────┐    ┌─────────────────────────────┐  │
│  │ MultiplayerServer│◄──►│ Client (Host's game instance)│ │
│  │  (local thread)  │    │                             │  │
│  └────────┬─────────┘    └─────────────────────────────┘  │
│           │                                               │
│           │ LiteNetLib UDP / Steam P2P                    │
└───────────┼──────────────────────────────────────────────┘
            │
    ┌───────┴───────┐
    │               │
┌───▼───┐     ┌───▼───┐
│Client A│     │Client B│
│(remote)│     │(remote)│
└────────┘     └────────┘
```

**Key classes:**

- `Multiplayer` (static) -- Central coordination point. Holds references to `MultiplayerGame`, `MultiplayerSession`, local server, Harmony instance, and settings.
- `MultiplayerServer` -- The server instance, runs on a separate thread when hosting. Contains the main server update loop (`MultiplayerServer:109`), manages player connections, and broadcasts commands.
- `MultiplayerSession` -- Manages the current multiplayer session state: client connection, player list, chat, desync state, arbiter process, and replay data.
- `MultiplayerGame` -- Container for game-level multiplayer state: `MultiplayerGameComp`, `MultiplayerWorldComp`, `AsyncWorldTimeComp`, and per-map `AsyncTimeComp`.

When hosting, the mod spawns a `MultiplayerServer` on a local thread. The host player runs **both** a server and client instance simultaneously. Remote players connect as clients.

## Deterministic Lockstep

Rather than sending the entire game state over the network each tick, the mod uses **deterministic lockstep**:

1. All clients run the same simulation code.
2. Only player **inputs** (commands) are transmitted over the network.
3. Given identical inputs at identical ticks, all clients produce identical outputs.
4. If determinism breaks, a "desync" is detected and reported.

This approach drastically reduces network bandwidth but requires strict determinism enforcement across all game logic, including any loaded mods.

## Network Protocol

### Transport Layer

The networking system uses a transport-agnostic abstraction via `ConnectionBase`:

```
ConnectionBase (abstract)
  ├── LiteNetLib UDP connections
  ├── Steam P2P connections
  └── LAN broadcast discovery
```

**Packet size limits:**
- Single packet maximum: 65,536 bytes
- Fragment packet size: 1,024 bytes each
- Total fragmented message: 33,554,432 bytes (32 MB)

Packets exceeding the single-packet limit are automatically fragmented via `SendFragmented()`.

### Packet Protocol

Packets are strongly typed via the `Packets` enum, prefixed by originator:

| Prefix | Examples |
|--------|----------|
| `Client_` | `Client_Protocol`, `Client_Command`, `Client_Username` |
| `Server_` | `Server_ProtocolOk`, `Server_Command`, `Server_Disconnect`, `Server_WorldData` |

Packet handlers are registered via attributes:

```csharp
// Direct binary data handler
[PacketHandler(Packets.Server_MapResponse)]
public void Handle(ByteReader data) { ... }

// Strongly-typed packet handler
[TypedPacketHandler]
public void Handle(ServerCommandPacket packet) { ... }

// Fragment accumulation handler
[FragmentedPacketHandler(Packets.Server_WorldData)]
public void Handle(FragmentedPacket packet) { ... }
```

The registration system uses IL emission to generate optimized invoker delegates, eliminating reflection overhead during packet processing.

### Packet Header Encoding

The header byte encodes:
- **Lower 6 bits**: Packet ID
- **Upper 2 bits**: Fragmentation state
  - `FragNone` (0x0) -- Complete packet
  - `FragMore` (0x40) -- More fragments follow
  - `FragEnd` (0x80) -- Final fragment

### Connection Lifecycle

Connections progress through a state machine:

```
ClientJoining → ClientLoading → ClientPlaying → Disconnected
```

**Joining Phase:**
1. Client sends `Client_Protocol` with protocol version
2. Server responds with `Server_ProtocolOk` + password requirement
3. Client sends `Client_Username` with credentials
4. Server validates and responds with `Server_JoinData`

**Loading Phase:**
1. Server sends world metadata via `Server_WorldDataStart`
2. Server fragments and transmits world data chunks
3. Client requests map data via `Client_RequestData`
4. Server responds with `Server_MapResponse`
5. Client transitions to `ClientPlaying`

**Playing Phase:**
- Clients send `Client_Command` packets
- Server broadcasts via `Server_Command` to all clients
- Commands are queued by tick for deterministic execution
- `Server_PlayerList` updates track active players

## Command System (ScheduledCommand)

The command system is the core mechanism by which player actions are synchronized. All player inputs are wrapped as `ScheduledCommand` objects and scheduled for execution at a specific game tick.

### ScheduledCommand Structure

```csharp
public class ScheduledCommand
{
    public const int NoFaction = -1;
    public const int Global = -1;
    public const int NoPlayer = -1;

    public readonly CommandType type;    // What kind of command
    public readonly int ticks;           // Game tick to execute at
    public readonly int factionId;       // Originating faction
    public readonly int mapId;           // Target map (-1 for global)
    public readonly int playerId;        // Source player (-1 for system)
    public readonly byte[] data;         // Serialized command payload
}
```

### CommandType Enum

```csharp
public enum CommandType : byte
{
    // Global scope
    GlobalTimeSpeed,
    TimeSpeedVote,
    PauseAll,
    CreateJoinPoint,
    InitPlayerData,

    // Mixed scope (can be global or map-specific)
    Sync,           // Sync system commands (methods, fields, delegates)
    DebugTools,     // Dev mode tools

    // Map scope
    MapTimeSpeed,
    Designator,     // Build/zone designators
    PlayerCount,
}
```

### Command Execution Flow

```
User Action (button click, UI interaction)
  → Sync Handler intercepts (SyncMethod/SyncField/SyncDelegate)
  → Serialize to bytes via SyncWorkerDictionary
  → Send as Client_Command packet to server
  → Server broadcasts to ALL clients via Server_Command
  → Clients queue command for execution at specific tick
  → All clients execute simultaneously at that tick
  → Deterministic outcome maintained
```

### CommandHandler (Server-side)

The `CommandHandler` enforces policies before broadcasting:

```csharp
public void Send(CommandType cmdType, int factionId, int mapId,
                 byte[] data, ServerPlayer? sourcePlayer = null)
{
    // Debug commands require dev mode permission
    if (debugCmd && !CanUseDevMode(sourcePlayer)) return;

    // Host-only commands check host status
    if (hostOnly && !sourcePlayer.IsHost) return;

    // Time control restrictions
    if (timeControl == TimeControl.HostOnly && !sourcePlayer.IsHost) return;

    var cmd = new ScheduledCommand(cmdType, server.gameTimer,
        factionId, mapId, sourcePlayer?.id ?? NoPlayer, data);

    server.worldData.mapCmds.GetOrAddNew(mapId).Add(Serialize(cmd));
    server.SendToPlaying(ServerCommandPacket.From(cmd));
}
```

## Async Time System

The mod implements an asynchronous time system allowing different maps to run at different speeds (when async mode is enabled).

### AsyncTimeComp (Per-Map)

Each map has an `AsyncTimeComp` that manages:
- Map tick count (`mapTicks`)
- Time speed (`timeSpeedInt`)
- A queue of `ScheduledCommand` objects (`cmds`)
- Random state (`randState`) -- seeded deterministically from map ID and world seed
- Tick lists for different ticker types (Normal, Rare, Long)

```csharp
public class AsyncTimeComp : IExposable, ITickable
{
    public Map map;
    public int mapTicks;
    public ulong randState;
    public Queue<ScheduledCommand> cmds = new();

    public AsyncTimeComp(Map map, int gameStartAbsTick = 0)
    {
        this.map = map;
        // Deterministic seed from map ID and world constant seed
        randState = (uint)Gen.HashCombineInt(map.uniqueID,
            Find.World.ConstantRandSeed);
    }
}
```

### AsyncWorldTimeComp (Global)

Manages world-level time progression and command queues for world-scope operations.

### Time Synchronization

- Clients do not advance game time immediately
- Commands execute at scheduled ticks, not in real-time
- All clients must process the same commands at identical ticks
- Time only advances after the command queue processes
- Sessions (trading, caravans) can force-pause specific maps

## State Synchronization Approach

### Three Synchronization Mechanisms

1. **SyncMethods** -- Intercept direct method calls via Harmony patches. Captures method arguments and target object identity for remote execution.

2. **SyncFields** -- Monitor field value changes triggered through UI interactions. The context system tracks which object the UI modification targets.

3. **SyncDelegates** -- Capture UI-triggered lambda expressions and delegate invocations. Essential for anonymous callbacks in UI code.

### Type Serialization

`SyncWorkerDictionary` maintains a registry mapping game types to serialization handlers:

| Dictionary | Purpose |
|-----------|---------|
| `SyncDictRimWorld` | Core RimWorld types (Thing, Pawn, Map, Faction, etc.) |
| `SyncDictDlc` | DLC-specific types (Ideology, Biotech, Anomaly) |
| `SyncDictMisc` | Miscellaneous types |
| `SyncDictMultiplayer` | Multiplayer mod's own types |

### Context System

The context system tracks execution state for synchronization:
- Mouse cell position (for targeting/placement)
- Selected objects (for field operations)
- UI interaction targets
- Current player faction
- Queue order state

Context flags are transmitted alongside commands via `SyncContext`.

## Handling Unity's Non-Determinism

RimWorld runs on Unity, which introduces several sources of non-determinism that the mod must handle:

### Interface vs. Simulation Separation

The mod strictly separates UI code from simulation code:

```csharp
// Key properties on the Multiplayer static class
public static bool Ticking =>
    AsyncWorldTimeComp.tickingWorld ||
    AsyncTimeComp.tickingMap != null ||
    ConstantTicker.ticking;

public static bool InInterface =>
    Client != null
    && !Ticking
    && !ExecutingCmds
    && !reloading
    && Current.ProgramState == ProgramState.Playing
    && LongEventHandler.currentEvent == null;

public static bool ShouldSync => InInterface && !dontSync;
```

Code paths check `Multiplayer.InInterface` or `Multiplayer.Ticking` to determine execution context. UI operations must not affect simulation state.

### Determinism Patches

Harmony patches enforce deterministic behavior by:
- Replacing random number generation with seeded sequences
- Controlling animation frame progression
- Replacing `DateTime.Now` and `Environment.TickCount` with deterministic alternatives
- Managing timer-based events
- Ensuring stable sorting

### Feedback Suppression

The mod suppresses certain game feedback to prevent duplicate notifications:
- Letter system modifications prevent duplicate messages
- Dialog suppression when commands execute remotely
- Sound/visual feedback filtering based on action origin (local vs. remote player)

## Arbiter System

The Arbiter is a headless RimWorld instance that runs alongside the host to provide an additional verification layer for desync detection.

```csharp
// From MultiplayerSession
public Process arbiter;
public bool ArbiterPlaying =>
    players.Any(p => p.type == PlayerType.Arbiter
        && p.status == PlayerStatus.Playing);
```

- The Arbiter launches automatically when hosting begins (triggered at `ClientUtil:201`)
- It runs as a separate OS process with the `-arbiter` command-line flag
- It participates in the game as a non-interactive client
- Its primary purpose is desync detection -- it compares its state opinions against the host
- The `SyncCoordinator` tracks `arbiterWasPlayingOnLastValidTick` for validation

## Session Management

`MultiplayerSession` manages the overall multiplayer session lifecycle:

```csharp
public class MultiplayerSession
{
    public string gameName;
    public int playerId;
    public ConnectionBase client;
    public int myFactionId;
    public List<PlayerInfo> players;
    public GameDataSnapshot dataSnapshot;
    public bool desynced;
    public Process arbiter;

    public void Stop()
    {
        client?.Close(MpDisconnectReason.Internal);
        arbiter?.TryKill();
    }
}
```

The `SessionManager` (in `Source/Client/Persistent/`) manages in-game sessions like trading, caravan forming, rituals, etc. These are distinct from the network session and represent synchronized game activities. See `session-system.md` for details.

## Game Initialization in MP Context

### Initialization Sequence

```
1. Native library setup (platform-specific)
2. Type reflection caching (CacheTypeHierarchy, CacheTypeByName)
3. Jitted methods initialization
4. Early Harmony patches application
5. Sync system registration:
   - SyncDelegates
   - SyncMethods
   - SyncFields
6. Late patches after all mods load
```

This sequencing ensures patches execute in correct dependency order and the synchronization system is ready before gameplay begins.

### Joining a Game

When a client joins:
1. Protocol version handshake
2. Username/password authentication
3. World data download (fragmented transfer)
4. Map data download per map
5. Initial state synchronization
6. Command queue catch-up (replaying missed commands)
7. Transition to `ClientPlaying` state

## How Mods Are Loaded in MP

### Mod Validation

All clients must have **identical** mod configurations:
- Same mods installed
- Same mod versions
- Same load order
- Same mod settings/configs

The `ModCompatibilityManager` validates mod lists during connection. Mismatches trigger disconnection with clear error messages.

### XML Mods

All XML-only mods are fully supported. They add definitions (Defs) that are loaded identically on all clients.

### C# Mods

C# mods are more complex because they can introduce non-deterministic behavior:
- Mods with custom UI that modifies game state need sync patches
- Mods with background threads or async operations can cause desyncs
- Mods that use custom RNG or `DateTime.Now` break determinism
- The Multiplayer API (`RimWorld.MultiplayerAPI` NuGet) enables mods to register their methods/fields for synchronization

### Multiplayer Compatibility Mod

The separate `rwmt/Multiplayer-Compatibility` repository provides compatibility patches for popular mods that don't natively support multiplayer.

## OnMainThread Component

The `OnMainThread` MonoBehaviour ensures thread safety by managing an action queue for main thread execution:

```csharp
public class OnMainThread : MonoBehaviour
{
    private static ActionQueue queue = new();

    public void Update()
    {
        queue.RunQueue(Log.Error);
        // Poll network events
        // Update synchronized fields
        // Send player cursors
        // Tick connections
    }

    public static void Enqueue(Action action) => queue.Enqueue(action);
    public static void Schedule(Action action, float delay) => ...;
}
```

This integrates asynchronous network operations with Unity's single-threaded game loop, ensuring all game state modifications happen on the main thread.

## Key Static Properties

Critical state-checking properties on the `Multiplayer` static class:

| Property | Meaning |
|----------|---------|
| `Multiplayer.Client` | Active connection (null if not in MP) |
| `Multiplayer.Ticking` | True during simulation ticks |
| `Multiplayer.InInterface` | True when in UI context (safe to sync) |
| `Multiplayer.ShouldSync` | True when sync calls should be intercepted |
| `Multiplayer.ExecutingCmds` | True during command execution |
| `Multiplayer.MapContext` | Current map being ticked or executing commands |
| `Multiplayer.RealPlayerFaction` | The actual player faction (ignoring multifaction context) |
| `Multiplayer.IsReplay` | True during replay playback |
| `Multiplayer.arbiterInstance` | True if this is the arbiter process |

## Sources

- [rwmt/Multiplayer GitHub](https://github.com/rwmt/Multiplayer)
- [DeepWiki: rwmt/Multiplayer](https://deepwiki.com/rwmt/Multiplayer)
- [HackMD Dev Wiki](https://hackmd.io/@rimworldmultiplayer/dev-home)
- [HackMD General Documentation](https://hackmd.io/@rimworldmultiplayer/dev-general)
