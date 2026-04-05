# Multiplayer Compatibility Reference

This directory contains comprehensive documentation for making RimWorld mods compatible with the [Multiplayer mod by Zetrith](https://github.com/rwmt/Multiplayer), with specific focus on RimTalk's architecture and requirements.

---

## Documents

### [1. Compatibility Guide](./compatibility-guide.md)

Step-by-step guide to adding multiplayer support to a RimWorld mod. Covers:
- Multiplayer architecture overview (deterministic lockstep model)
- The Multiplayer API (MAPI) -- NuGet package, assembly references
- Soft dependency patterns (conditional compilation, runtime detection)
- Initialization boilerplate (`MP.RegisterAll()`)
- The three sync primitives: SyncMethod, SyncField, SyncDelegate
- SyncWorkers for custom types
- Key API properties and helper patterns
- Host-only vs all-client code separation
- Testing multiplayer compatibility

### [2. Common Patterns](./common-patterns.md)

Catalog of recurring MP sync patterns with concrete code examples:
- Syncing button clicks (Command_Action gizmos)
- Syncing dialog/window inputs
- Syncing settings and field changes (SyncField + Watch, safe defaults)
- ITab interaction sync
- Designator sync
- FloatMenu action sync
- Bill/recipe modification sync
- Async result injection (host-only generation + SyncMethod relay)
- Caravan/trade session sync
- Deterministic iteration patterns
- Deterministic random selection
- Safe UI state access

### [3. Anti-Patterns](./anti-patterns.md)

Code patterns that will cause desyncs, with explanations and correct alternatives:
- `System.Random` in tick code
- Dictionary/HashSet iteration in game logic
- Static mutable state from UI accessed during ticks
- Async operations during game simulation
- `DateTime.Now` in deterministic code
- Non-deterministic LINQ operations (`AsParallel`, unordered `GroupBy`)
- Accessing UI state from game logic (`Find.CurrentMap`, `Find.Selector`)
- File I/O during ticks
- Network calls during deterministic execution
- Floating-point non-determinism
- `string.GetHashCode()` for deterministic logic
- Hediff/Thing creation at inconsistent points

### [4. Debugging Desyncs](./debugging-desyncs.md)

How to identify, diagnose, and fix desync issues:
- How the SyncCoordinator and ClientSyncOpinion work
- Desync report location and anatomy
- Reading execution traces (finding the divergence point)
- Common desync signatures and their causes
- Step-by-step debugging workflow (reproduce, isolate, diagnose, fix, verify)
- Built-in Multiplayer debug tools
- Reproducing desyncs reliably
- Advanced custom diagnostics
- Prevention checklist

### [5. Case Studies](./case-studies.md)

Real-world examples from the Multiplayer Compatibility project:
- Vanilla Expanded Framework (abilities, processes, MVCF, hiring)
- Allow Tool (designator sync)
- Deep Storage (ITab fields)
- Gastronomy (complex window + order system)
- Simple Sidearms (gizmo delegate sync)
- Smart Speed (time control sync)
- Blueprints (mouse position context)
- Character Editor (pawn modification sync)
- Mods with async operations and HTTP API calls
- Universal principles extracted from case studies
- Mapping to RimTalk's components

### [6. RimTalk-Specific Considerations](./rimtalk-considerations.md)

Deep analysis of every RimTalk component for MP compatibility:
- Component-by-component analysis (TalkService, MultiplayerBridge, MpSettings, Cache, PawnState, TickManagerPatch, AIService, all Harmony patches, CustomDialogueService, PersonaService, WorldComponent, Settings UI)
- Remaining risks and edge cases
- Proposed architecture improvements
- Testing checklist for MP validation
- Current MP safety status summary

---

## Key Architectural Decision

RimTalk uses the **host-only generation + SyncMethod relay** pattern:

```
                   HOST                              ALL CLIENTS
              =============                     ===================
              AI API Call                        
              (background thread)               
                   |                            
              Queue result                      
              (ConcurrentQueue)                 
                   |                            
              GameComponentUpdate               
              (dequeue + call sync)             
                   |                            
                   +--------> [SyncMethod] ------> Execute on all
                              SyncApplyInteraction  clients at same tick
                                                    (PlayLogEntry + thoughts)
```

This ensures:
- Only one client (the host) makes API calls
- API responses are injected into game state deterministically
- All clients see identical dialogue at identical ticks
- No random state is consumed differently between clients

---

## External References

- [Multiplayer Mod Source](https://github.com/rwmt/Multiplayer)
- [Multiplayer API Source + Wiki](https://github.com/rwmt/MultiplayerAPI)
- [MAPI Documentation (HackMD)](https://hackmd.io/@rimworldmultiplayer/dev-mapi)
- [Detailed API Documentation (HackMD)](https://hackmd.io/@rimworldmultiplayer/dev-detailed)
- [Multiplayer Compatibility Project](https://github.com/rwmt/Multiplayer-Compatibility)
- [Determinism and Desyncs (DeepWiki)](https://deepwiki.com/rwmt/Multiplayer/7-determinism-and-desyncs)
- [MP FAQ](https://rimworldmultiplayer.com/about/faq/)
- [Zetrith/Multiplayer Wiki - Desyncs](https://github.com/Zetrith/Multiplayer/wiki/Desyncs)
- [Zetrith/Multiplayer Wiki - Mod Support](https://github.com/Zetrith/Multiplayer/wiki/Mod-support)
