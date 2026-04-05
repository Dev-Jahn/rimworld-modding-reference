# RimWorld Modding Reference

A comprehensive technical reference covering RimWorld internals, modding APIs, and Multiplayer mod compatibility.

> **Note:** This documentation was originally written out of personal necessity while developing [RimTalk](https://github.com/jlibrary/RimTalk) extensions and [Multiplayer](https://github.com/rwmt/Multiplayer)-integrated mods. All documents were **auto-generated using an agentic AI workflow** (Claude Code with parallel research agents), which makes them particularly well-suited as a **RAG (Retrieval-Augmented Generation) reference** for agentic development workflows in the RimWorld modding space.
>
> Feel free to use this however you like. Since these documents are AI-generated, there may be inaccuracies or outdated information. **Pull requests and issues are very welcome** -- if you spot anything wrong, please don't hesitate to open a PR or file an issue.

---

## Contents

**57 documents | ~30,700 lines | 9 sections**

| # | Section | Description | Docs |
|---|---------|-------------|------|
| 01 | [RimWorld Core Architecture](01-rimworld-core/INDEX.md) | Game engine, tick system, Def system, save/load, map/world | 6 |
| 02 | [Modding Fundamentals](02-modding-fundamentals/INDEX.md) | Mod structure, Harmony 2.x, XML patching, C# patterns, assets | 6 |
| 03 | [Gameplay Systems](03-gameplay-systems/INDEX.md) | Jobs, AI/ThinkTree, social, needs, combat, skills/stats | 7 |
| 04 | [Multiplayer Mod Architecture](04-multiplayer-mod/INDEX.md) | Zetrith MP internals, Sync system, determinism, API, sessions | 6 |
| 05 | [Events & Incidents](05-events-incidents/INDEX.md) | Incidents, storyteller, game conditions, signals/letters, quests | 6 |
| 06 | [Items & Things](06-items-things/INDEX.md) | Thing hierarchy, equipment, buildings, crafting, drugs | 6 |
| 07 | [UI System](07-ui-system/INDEX.md) | Windows, widgets, gizmos, inspector tabs, mod settings | 6 |
| 08 | [Advanced Topics](08-advanced-topics/INDEX.md) | Performance, debugging, threading, compatibility, localization, distribution | 7 |
| 09 | [Multiplayer Compatibility](09-multiplayer-compatibility/INDEX.md) | MP compat guide, sync patterns, anti-patterns, desync debugging, case studies | 7 |

See [INDEX.md](INDEX.md) for full per-document descriptions.

## Quick Start

**Building a new mod feature?**
Start with [C# Patterns](02-modding-fundamentals/csharp-patterns.md), then the relevant system doc, then check [MP Common Patterns](09-multiplayer-compatibility/common-patterns.md).

**Debugging a desync?**
Go to [Debugging Desyncs](09-multiplayer-compatibility/debugging-desyncs.md) and cross-check against [Anti-Patterns](09-multiplayer-compatibility/anti-patterns.md).

**Making your mod MP-compatible?**
Read [Compatibility Guide](09-multiplayer-compatibility/compatibility-guide.md) and study the [Case Studies](09-multiplayer-compatibility/case-studies.md).

## Related Projects

- [RimTalk](https://github.com/jlibrary/RimTalk) -- LLM-powered dynamic pawn dialogue mod for RimWorld
- [Multiplayer](https://github.com/rwmt/Multiplayer) -- RimWorld Multiplayer mod by Zetrith
- [Multiplayer API](https://github.com/rwmt/MultiplayerAPI) -- API for MP-compatible mod development
- [Multiplayer Compatibility](https://github.com/rwmt/Multiplayer-Compatibility) -- Community compatibility patches

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
