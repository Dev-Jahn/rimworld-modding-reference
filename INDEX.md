# RimWorld Modding Reference Documentation

> Technical reference for developing an integrated Multiplayer mod based on RimTalk
> 57 documents | ~30,700 lines | As of 2026-04-05

---

## Table of Contents

### 01. RimWorld Core Architecture — [`01-rimworld-core/`](01-rimworld-core/INDEX.md)
Game engine structure, tick system, Def system, save/load, map/world structure

| Document | Description |
|----------|-------------|
| [game-architecture.md](01-rimworld-core/game-architecture.md) | Unity integration, Root/Root_Play lifecycle, initialization sequence, singletons (Current, Find, Game) |
| [tick-system.md](01-rimworld-core/tick-system.md) | TickManager, TimeSpeed, tick intervals (Normal/Rare/Long), game time to real time conversion, HashOffset |
| [def-system.md](01-rimworld-core/def-system.md) | 50+ Def type hierarchy, DefDatabase, XML loading pipeline, inheritance, PatchOperation, DefModExtension |
| [save-load.md](01-rimworld-core/save-load.md) | IExposable, full Scribe system (Values/Refs/Deep/Collections/Defs), cross-referencing, save format |
| [map-world-structure.md](01-rimworld-core/map-world-structure.md) | Map 70+ managers, World/WorldObject, cell system, Region/Room/District, Zone/Area |

### 02. Modding Fundamentals — [`02-modding-fundamentals/`](02-modding-fundamentals/INDEX.md)
Mod structure, Harmony patching, XML modding, C# patterns, asset pipeline

| Document | Description |
|----------|-------------|
| [mod-structure.md](02-modding-fundamentals/mod-structure.md) | Directory layout, About.xml, LoadFolders.xml, assembly loading, Mod/ModSettings classes |
| [harmony-patching.md](02-modding-fundamentals/harmony-patching.md) | Full Harmony 2.x API — Prefix/Postfix/Transpiler/Finalizer/Reverse, priority, debugging |
| [xml-modding.md](02-modding-fundamentals/xml-modding.md) | 11 PatchOperation types, XPath, Def inheritance, MayRequire, major Def templates |
| [csharp-patterns.md](02-modding-fundamentals/csharp-patterns.md) | StaticConstructorOnStartup, DefOf, ThingComp, MapComponent, Gizmo, Designator, PlaceWorker |
| [asset-pipeline.md](02-modding-fundamentals/asset-pipeline.md) | Texture/sound/material loading, Graphic classes, ShaderDatabase, SoundDef |

### 03. Gameplay Systems — [`03-gameplay-systems/`](03-gameplay-systems/INDEX.md)
Job, AI, social, needs, combat, skills/stats

| Document | Description |
|----------|-------------|
| [job-system.md](03-gameplay-systems/job-system.md) | JobDef/JobDriver/JobGiver, Toil lifecycle, WorkGiver, reservation system, custom Job implementation |
| [ai-behavior.md](03-gameplay-systems/ai-behavior.md) | ThinkTree (Constant/Main), ThinkNode, MentalState, Lord/LordJob/LordToil, Duty |
| [social-system.md](03-gameplay-systems/social-system.md) | InteractionDef/Worker, RelationDef, opinion/mood, ThoughtDef, social fights, ideology |
| [needs-system.md](03-gameplay-systems/needs-system.md) | Need hierarchy, Food/Rest/Joy/Mood thresholds, JoyKindDef, custom Need implementation |
| [combat-system.md](03-gameplay-systems/combat-system.md) | Damage pipeline, Verb system, projectiles, armor calculation, cover, BodyPart, Hediff/HediffComp |
| [skills-stats.md](03-gameplay-systems/skills-stats.md) | StatDef/StatWorker/StatPart, stat calculation pipeline, SkillRecord, TraitDef |

### 04. Multiplayer Mod Architecture — [`04-multiplayer-mod/`](04-multiplayer-mod/INDEX.md)
Zetrith MP mod internals, Sync system, determinism, API, sessions

| Document | Description |
|----------|-------------|
| [architecture.md](04-multiplayer-mod/architecture.md) | Host/Client model, deterministic lockstep, network protocol, ScheduledCommand, Arbiter |
| [sync-system.md](04-multiplayer-mod/sync-system.md) | SyncMethod/SyncField/SyncWorker/SyncDelegate, SyncContext, type serialization, callbacks |
| [determinism.md](04-multiplayer-mod/determinism.md) | RNG control, Dictionary ordering, static state, DateTime, threading, hash codes, desync detection |
| [multiplayer-api.md](04-multiplayer-mod/multiplayer-api.md) | Full MP class API (RegisterAll/SyncMethod/SyncWorker/WatchBegin), NuGet setup |
| [session-system.md](04-multiplayer-mod/session-system.md) | Session/ExposableSession hierarchy, SessionManager, dialog patterns, custom sessions |

### 05. Events & Incidents — [`05-events-incidents/`](05-events-incidents/INDEX.md)
Incidents, storyteller, game conditions, signals/letters, quests

| Document | Description |
|----------|-------------|
| [incident-system.md](05-events-incidents/incident-system.md) | IncidentDef/Worker, IncidentParms, categories, IncidentQueue, custom incidents |
| [storyteller-system.md](05-events-incidents/storyteller-system.md) | StorytellerDef/Comp, threat point calculation, population intent, adaptation factor, difficulty |
| [game-conditions.md](05-events-incidents/game-conditions.md) | GameCondition/Manager, 15+ built-in conditions, custom implementation (AcidRain example) |
| [signals-letters.md](05-events-incidents/signals-letters.md) | SignalManager, LetterDef (12 types), ChoiceLetter, Messages system |
| [quest-system.md](05-events-incidents/quest-system.md) | Quest/QuestScriptDef, Slate, QuestNode/QuestPart, reward system |

### 06. Items & Things — [`06-items-things/`](06-items-things/INDEX.md)
Thing system, equipment, buildings, crafting, drugs/consumables

| Document | Description |
|----------|-------------|
| [thing-system.md](06-items-things/thing-system.md) | Thing hierarchy, full ThingDef fields, ThingComp pattern, spawning, quality/stuff, graphic rendering |
| [items-equipment.md](06-items-things/items-equipment.md) | Weapons (melee/ranged), apparel, Verb/Tool system, equipment/inventory management |
| [buildings.md](06-items-things/buildings.md) | Building hierarchy, Blueprint/Frame, power system, workbenches, turrets, custom buildings |
| [crafting-recipes.md](06-items-things/crafting-recipes.md) | RecipeDef, ingredient filters, RecipeWorker, Bill system, ResearchProjectDef |
| [drugs-consumables.md](06-items-things/drugs-consumables.md) | Drug architecture, IngestibleProperties, addiction/tolerance/overdose, custom drug guide |

### 07. UI System — [`07-ui-system/`](07-ui-system/INDEX.md)
Windows, widgets/drawing, gizmos, inspector tabs, mod settings UI

| Document | Description |
|----------|-------------|
| [window-system.md](07-ui-system/window-system.md) | Window lifecycle, WindowStack, Dialog classes, FloatMenu, custom windows |
| [widgets-drawing.md](07-ui-system/widgets-drawing.md) | Full Widgets methods, Text class, Listing_Standard, Tooltip, Rect, table layouts |
| [gizmo-system.md](07-ui-system/gizmo-system.md) | Command_Action/Toggle/Target, Designator, GetGizmos patterns, grouping/merging |
| [inspector-tabs.md](07-ui-system/inspector-tabs.md) | ITab system, custom tab implementation, MainTabWindow, MainButtonDef |
| [mod-settings-ui.md](07-ui-system/mod-settings-ui.md) | DoSettingsWindowContents, Scribe serialization, multi-tab, validation, reset |

### 08. Advanced Topics — [`08-advanced-topics/`](08-advanced-topics/INDEX.md)
Performance, debugging, threading, mod compatibility, localization, distribution

| Document | Description |
|----------|-------------|
| [performance.md](08-advanced-topics/performance.md) | Profiling (Dub's Analyzer), caching, GC pressure reduction, ListerThings, HashSet vs List |
| [debugging.md](08-advanced-topics/debugging.md) | Dev mode, debug actions, ILSpy/dnSpy, IDE debugging (Doorstop), common error interpretation |
| [threading-async.md](08-advanced-topics/threading-async.md) | Unity main thread, Task.Run patterns, ConcurrentQueue, LongEventHandler, Harmony thread safety |
| [mod-compatibility.md](08-advanced-topics/mod-compatibility.md) | Soft dependencies, Harmony conflicts, conditional patches, CE/VEF compatibility |
| [localization.md](08-advanced-topics/localization.md) | Keyed/DefInjected translations, GrammarResolver, RulePackDef, plurals |
| [distribution.md](08-advanced-topics/distribution.md) | Steam Workshop, multi-version, CI/CD (GitHub Actions), build scripts |

### 09. Multiplayer Compatibility — [`09-multiplayer-compatibility/`](09-multiplayer-compatibility/INDEX.md)
MP compatibility guide, patterns/anti-patterns, desync debugging, case studies, RimTalk analysis

| Document | Description |
|----------|-------------|
| [compatibility-guide.md](09-multiplayer-compatibility/compatibility-guide.md) | Step-by-step MP compatibility guide, soft dependencies, MAPI NuGet, Sync primitives |
| [common-patterns.md](09-multiplayer-compatibility/common-patterns.md) | 12 sync patterns (Gizmo, Dialog, Settings, ITab, FloatMenu, Bill, async result injection) |
| [anti-patterns.md](09-multiplayer-compatibility/anti-patterns.md) | 12 desync-causing anti-patterns (System.Random, Dictionary iteration, static state, DateTime, etc.) |
| [debugging-desyncs.md](09-multiplayer-compatibility/debugging-desyncs.md) | SyncCoordinator, desync report interpretation, 16-step debugging workflow |
| [case-studies.md](09-multiplayer-compatibility/case-studies.md) | 9 real compatibility patch analyses (VEF, Allow Tool, Smart Speed, Character Editor, etc.) |
| [rimtalk-considerations.md](09-multiplayer-compatibility/rimtalk-considerations.md) | Full RimTalk source analysis, risk identification, architecture improvements, 20+ test scenarios |

---

## Document Statistics

| Section | Files | Lines |
|---------|-------|-------|
| 01 - RimWorld Core | 6 | ~3,320 |
| 02 - Modding Fundamentals | 6 | ~3,390 |
| 03 - Gameplay Systems | 7 | ~3,920 |
| 04 - Multiplayer Mod | 6 | ~3,320 |
| 05 - Events/Incidents | 6 | ~3,210 |
| 06 - Items/Things | 6 | ~3,990 |
| 07 - UI System | 6 | ~3,150 |
| 08 - Advanced Topics | 7 | ~3,740 |
| 09 - MP Compatibility | 7 | ~2,700 |
| **Total** | **57** | **~30,700** |

## Usage Guide

### When Adding New Features
1. Refer to the relevant system docs (e.g., custom event → `05-events-incidents/incident-system.md`)
2. Check C# patterns → `02-modding-fundamentals/csharp-patterns.md`
3. MP compatibility check → `09-multiplayer-compatibility/common-patterns.md` + `anti-patterns.md`

### When Desyncs Occur
1. `09-multiplayer-compatibility/debugging-desyncs.md` — debugging workflow
2. `04-multiplayer-mod/determinism.md` — determinism violation causes
3. `09-multiplayer-compatibility/anti-patterns.md` — 12 anti-pattern checklist

### When Extending RimTalk for MP
1. `09-multiplayer-compatibility/rimtalk-considerations.md` — current state analysis + improvements
2. `09-multiplayer-compatibility/case-studies.md` — similar mod case studies
3. `04-multiplayer-mod/sync-system.md` — Sync primitives reference
