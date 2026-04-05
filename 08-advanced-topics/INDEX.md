# 08 - Advanced Topics

Reference documents covering advanced RimWorld modding topics for experienced developers.

## Contents

| Document | Description |
|---|---|
| [Performance Optimization](./performance.md) | Profiling tools, caching strategies, GC pressure reduction, tick rate management, ListerThings, GenClosest, texture and material caching |
| [Debugging Techniques](./debugging.md) | Development mode, debug actions, logging, decompilers (ILSpy, dnSpyEx), Doorstop debugger setup, common error messages, debug drawing |
| [Threading and Async](./threading-async.md) | Unity main thread constraints, Task.Run patterns, ConcurrentQueue/ConcurrentDictionary, producer-consumer patterns, LongEventHandler |
| [Mod Compatibility](./mod-compatibility.md) | Runtime mod detection, soft dependencies, Harmony patch ordering, PatchOperationFindMod, LoadFolders.xml conditional loading, CE/VEF integration |
| [Localization](./localization.md) | Language folder structure, Keyed and DefInjected translations, TaggedString, GrammarResolver, RulePackDef, adding language support |
| [Mod Distribution](./distribution.md) | Steam Workshop publishing, About.xml, multi-version support, LoadFolders.xml, build automation, CI/CD with GitHub Actions, Krafs.Rimworld.Ref |

## Prerequisites

These documents assume familiarity with:

- C# and .NET Framework 4.8
- Basic RimWorld modding (Defs, ThingComps, Harmony patching)
- XML patch operations
- The RimWorld mod folder structure

## Key External Resources

- [Harmony Documentation](https://harmony.pardeike.net/) -- official Harmony library docs
- [Krafs.Rimworld.Ref](https://github.com/krafs/RimRef) -- NuGet reference assemblies
- [RimCI](https://github.com/krafs/RimCI) -- GitHub Actions CI/CD template
- [Dub's Performance Analyzer](https://github.com/simplyWiri/Dubs-Performance-Analyzer) -- profiling tool
- [Rimworld-Doorstop](https://github.com/pardeike/Rimworld-Doorstop) -- debugging enabler
- [ILSpy](https://github.com/icsharpcode/ILSpy) -- recommended decompiler
- [RimWorld Modding Wiki](https://rimworldwiki.com/wiki/Modding) -- community wiki
