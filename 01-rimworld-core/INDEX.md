# RimWorld Core Architecture Reference

Technical reference documentation for RimWorld's core game systems, written for mod developers who need deep knowledge of the engine internals.

## Files

| File | Description |
|------|-------------|
| [game-architecture.md](game-architecture.md) | Unity integration, MonoBehaviour lifecycle (`Root`, `Root_Play`, `Root_Entry`), game initialization sequence (`PlayDataLoader.DoPlayLoad`), core singletons (`Current`, `Find`, `Game`), scene management, game loop, threading model |
| [tick-system.md](tick-system.md) | `TickManager` mechanics, `TimeSpeed` enum and multipliers, tick intervals (Normal/Rare/Long), game time mapping (ticks to hours/days/years), frame vs tick distinction, `DoSingleTick` flow, component ticking, `HashOffset` distribution |
| [def-system.md](def-system.md) | Complete Def hierarchy (40+ types), `DefDatabase<T>`, XML loading pipeline, Def inheritance (`Abstract`/`ParentName`), `DefModExtension`, `DefOf` pattern, all PatchOperation types, runtime def injection, custom Def classes, `MayRequire` |
| [save-load.md](save-load.md) | Scribe serialization system, `IExposable` interface, `Scribe_Values`/`Scribe_References`/`Scribe_Deep`/`Scribe_Collections`/`Scribe_Defs`, `LookMode` enum, cross-referencing during load, `LoadSaveMode` phases, save file XML format |
| [map-world-structure.md](map-world-structure.md) | `Map` class (70+ managers/grids), `World` class, `WorldGrid` and tiles, cell system (`IntVec3`, `CellRect`), Region/Room/District spatial partitioning, terrain system, thing placement, Zone and Area systems, `MapComponent`/`WorldComponent` |

## How to Use This Reference

These documents are organized from high-level architecture down to specific subsystem details. For a new mod developer:

1. Start with **game-architecture.md** to understand how RimWorld boots, how scenes work, and where to hook in
2. Read **tick-system.md** to understand the simulation loop and timing
3. Consult **def-system.md** when creating or modifying game content
4. Use **save-load.md** when your mod needs to persist data
5. Reference **map-world-structure.md** when working with spatial data, maps, or world-level features

## Key Access Patterns

```csharp
// Game state
Current.Game                    // Active Game instance
Current.ProgramState            // Entry, Playing, MapInitializing

// Via Find (convenience shortcuts)
Find.TickManager                // Tick system
Find.CurrentMap                 // Active map
Find.World                     // World instance
Find.FactionManager             // Factions
Find.Selector                   // UI selection

// Components
map.GetComponent<T>()           // MapComponent
Find.World.GetComponent<T>()    // WorldComponent
Current.Game.GetComponent<T>()  // GameComponent

// Defs
DefDatabase<ThingDef>.GetNamed("Steel")
ThingDefOf.Steel                // DefOf pattern
```

## Relevant Resources

- [RimWorld Wiki Modding Tutorials](https://rimworldwiki.com/wiki/Modding_Tutorials)
- [RimWorld Modding Wiki](https://rimworldmodding.wiki.gg)
- [RimWorld Modding Resources](https://spdskatr.github.io/RWModdingResources/)
- [HugsLib Wiki](https://github.com/UnlimitedHugs/RimworldHugsLib/wiki)
- Decompiled source (via ILSpy or [GitHub repositories](https://github.com/Chillu1/RimWorldDecompiled) -- personal use only per EULA)
