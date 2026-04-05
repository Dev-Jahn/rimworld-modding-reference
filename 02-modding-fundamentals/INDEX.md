# Modding Fundamentals

Comprehensive reference for RimWorld modding patterns, systems, and APIs. Written for experienced C# developers building complex mods.

## Contents

1. **[Mod Structure](mod-structure.md)** -- Directory layout, About.xml format, LoadFolders.xml, assembly loading order, Mod class lifecycle, ModSettings serialization, ModContentPack.

2. **[Harmony Patching](harmony-patching.md)** -- Complete Harmony 2.x API reference. Prefix, postfix, transpiler, finalizer, and reverse patches. Priority ordering, auxiliary methods (Prepare, TargetMethod, Cleanup), AccessTools, attribute-based and manual patching, debugging techniques.

3. **[XML Modding](xml-modding.md)** -- All PatchOperation types with examples, XPath syntax, conditional patches (PatchOperationConditional, PatchOperationFindMod), Def inheritance (Name/ParentName/Abstract), common XML patterns for items, buildings, recipes, research, thoughts.

4. **[C# Modding Patterns](csharp-patterns.md)** -- StaticConstructorOnStartup, DefOf classes, ThingComp/CompProperties pattern, MapComponent/WorldComponent/GameComponent, Gizmo system (Command_Action, Command_Toggle), Designator and PlaceWorker classes, DefModExtension, ExposeData serialization, debugging with Verse.Log.

5. **[Asset Pipeline](asset-pipeline.md)** -- Texture loading (ContentFinder), sound system (SoundDef, SubSoundDef, Sustainer), material system (MaterialPool, MaterialRequest), graphic system (GraphicDatabase, Graphic_Single, Graphic_Multi, Graphic_StackCount), shader system (ShaderDatabase), custom rendering (GenDraw, MeshPool).
