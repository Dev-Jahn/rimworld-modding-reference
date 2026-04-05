# Multiplayer Mod Reference Documentation

> Comprehensive reference for Zetrith's RimWorld Multiplayer mod (rwmt/Multiplayer).
> Written as a development guide for building RimTalk's multiplayer compatibility layer.

## Quick Links

| Resource | URL |
|----------|-----|
| Multiplayer GitHub | https://github.com/rwmt/Multiplayer |
| Multiplayer API GitHub | https://github.com/rwmt/MultiplayerAPI |
| Multiplayer API NuGet | https://www.nuget.org/packages/RimWorld.MultiplayerAPI |
| HackMD Dev Wiki | https://hackmd.io/@rimworldmultiplayer/dev-home |
| HackMD MAPI Docs | https://hackmd.io/@rimworldmultiplayer/dev-mapi |
| Multiplayer Compatibility | https://github.com/rwmt/Multiplayer-Compatibility |
| Discord | https://discord.gg/S4bxXpv |
| DeepWiki Analysis | https://deepwiki.com/rwmt/Multiplayer |

## Documents in This Reference

### [Architecture](architecture.md)
Overall architecture of the Multiplayer mod:
- Host/client model and `MultiplayerServer`/`MultiplayerSession`
- Deterministic lockstep approach
- Network protocol (LiteNetLib UDP, Steam P2P, packet types, fragmentation)
- Command system (`ScheduledCommand`, `CommandType`, `CommandHandler`)
- Async time system (`AsyncTimeComp`, `AsyncWorldTimeComp`)
- State synchronization approach (three sync mechanisms)
- Handling Unity's non-deterministic aspects
- Arbiter system for desync verification
- Game initialization sequence in MP context
- Mod loading and validation in multiplayer

### [Sync System](sync-system.md)
The synchronization framework in detail:
- `[SyncMethod]` attribute and `ISyncMethod` interface
- `[SyncField]` attribute, `ISyncField`, and field watching (`WatchBegin`/`WatchEnd`)
- `SyncWorker` system for custom type serialization
- `ISyncDelegate` for lambda/delegate synchronization
- `SyncContext` enum and context flags
- `SyncType` and type serialization pipeline
- Handler registration and ID assignment
- Pre/post sync callbacks
- `SyncTransformer` for value transformation
- Common patterns for mod compatibility

### [Determinism](determinism.md)
Everything about maintaining determinism:
- Interface vs. simulation separation
- RNG control (`Rand.PushState`/`PopState`)
- Dictionary iteration order pitfalls
- Static mutable state problems
- `DateTime.Now` and `Environment.TickCount` issues
- Threading and background task dangers
- Hash code non-determinism
- Floating-point considerations
- Collection ordering in LINQ
- String comparison culture issues
- Desync detection system (`SyncCoordinator`, `ClientSyncOpinion`)
- Desync debugging and reports
- Comprehensive checklist for mod developers

### [Multiplayer API](multiplayer-api.md)
Complete API surface documentation:
- `MP` static class -- all properties and methods
- `MP.enabled`, `MP.IsInMultiplayer`, `MP.IsHosting`, `MP.InInterface`
- `MP.IsExecutingSyncCommand`, `MP.IsExecutingSyncCommandIssuedBySelf`
- `MP.RegisterAll()`, `MP.RegisterSyncMethod()`, `MP.RegisterSyncField()`
- `MP.RegisterSyncDelegate()`, `MP.RegisterSyncWorker<T>()`
- `MP.WatchBegin()`, `MP.Watch()`, `MP.WatchEnd()`
- Dialog and letter registration
- Session manager access
- Player information
- NuGet package setup and API versioning

### [Session System](session-system.md)
Game sessions and dialog handling:
- `Session`, `ExposableSession`, `SemiPersistentSession` classes
- `ITickingSession`, `ISessionWithTransferables`, `ISessionWithCreationRestrictions`
- `SessionManager` and session lifecycle
- Caravan forming as a case study
- Dialog/window handling patterns in multiplayer
- Creating custom sessions step-by-step
- Session and async time interaction

## Key Concepts for RimTalk Integration

### What RimTalk Must Handle

1. **LLM API calls are inherently non-deterministic.** Response content, timing, and availability differ per client. RimTalk MUST ensure that API calls do not affect the deterministic simulation directly.

2. **UI-only operations are safe.** Displaying talk bubbles, showing debug windows, and rendering overlays do not need sync if they don't modify game state.

3. **Game state changes MUST be synced.** When dialogue creates mood effects (`ThoughtDef`), social interactions (`PlayLogEntry`), or modifies pawn state, these must go through the sync system.

4. **Background threads must not touch game state.** RimTalk's `Task.Run()` for API calls is fine, but results must be queued and processed on the main thread during ticks or through synced methods.

5. **Settings that affect simulation must be identical.** Prompt presets, context filters, and event filters that change what dialogue is generated or how it affects gameplay must be synced.

### Critical MP Properties to Check

```csharp
// Is multiplayer mod loaded?
if (MP.enabled)

// Are we in an active MP game?
if (MP.IsInMultiplayer)

// Is this the host?
if (MP.IsHosting)

// Are we in UI context (safe to intercept for sync)?
if (MP.InInterface)

// Was this sync command from the local player?
if (MP.IsExecutingSyncCommandIssuedBySelf)
```

### Architecture Decision Points

| Decision | Recommendation |
|----------|---------------|
| Who makes API calls? | Host only (via `MP.IsHosting`) |
| Where do results go? | Synced to all via `[SyncMethod]` |
| How are bubbles displayed? | Local rendering, no sync needed |
| How are mood effects applied? | Through synced method on main thread |
| How are settings handled? | Sync critical settings; cosmetic settings local |
| How is pawn selection decided? | Deterministic algorithm, same on all clients |

## Version Information

| Component | Version |
|-----------|---------|
| Multiplayer Mod | 0.10.5+ |
| Protocol Version | 52 |
| MAPI Version | 0.6 |
| NuGet Package | `RimWorld.MultiplayerAPI 0.6.0` |
| Target RimWorld | 1.5+ |
| Networking | LiteNetLib (UDP) + Steam P2P |
| Patching | Harmony v2 |
