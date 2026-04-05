# 03 - Gameplay Systems

Reference documentation for RimWorld's core gameplay systems. These documents cover the internal architectures, class hierarchies, XML definitions, and C# APIs that drive pawn behavior, combat, social interactions, and progression.

## Contents

| Document | Covers |
|----------|--------|
| [Job System](job-system.md) | JobDef, JobDriver, JobGiver, WorkGiver, WorkType, Toils, reservation system, pathfinding integration, and custom job implementation patterns |
| [AI and Behavior](ai-behavior.md) | ThinkTree structure, ThinkNode hierarchy, mental states and breaks, Lord system (LordJob, LordToil, Transitions, Triggers), duty system, and AI for different pawn types |
| [Social System](social-system.md) | InteractionDef, InteractionWorker, RelationDef, opinion system, mood/thought system, social fights, and Ideology integration |
| [Needs System](needs-system.md) | Need class hierarchy, NeedDef, custom Need implementation, Need_Mood and thought stacking, JoyGiver/JoyKind system |
| [Combat System](combat-system.md) | DamageDef, DamageWorker, Verb system, projectiles, armor/penetration calculations, cover, body part system, and Hediff system (HediffDef, HediffComp) |
| [Skills and Stats](skills-stats.md) | StatDef, StatWorker, stat calculation pipeline, StatPart system, SkillDef, learning/decay, TraitDef with degrees |

## System Interconnections

These systems do not operate in isolation. Key connections:

- **Jobs + AI**: ThinkTrees select Jobs through JobGivers; the Lord system assigns Duties that reference ThinkTrees containing JobGivers.
- **Social + Needs**: Interactions create Thoughts, which feed into Need_Mood. Low mood triggers mental breaks (AI behavior).
- **Combat + Skills**: Shooting/Melee skills modify stat values used in Verb accuracy. DamageWorkers apply HediffDefs to body parts.
- **Stats + Traits**: Traits provide statOffsets and statFactors applied during stat calculation. Skills map to stat bonuses via SkillNeed definitions.
- **Needs + Jobs**: Need levels drive job priority (hungry pawns seek food, tired pawns seek beds). JoyGivers produce Jobs for recreation.
- **Hediffs + Stats**: Hediff stages apply capMods (capacity modifiers) and statOffsets that feed into the stat pipeline.

## Quick Reference: Where to Find Things

| Looking For | Location |
|------------|----------|
| How pawns decide what to do | [AI and Behavior](ai-behavior.md) -- ThinkTree section |
| How to make a pawn do custom work | [Job System](job-system.md) -- Custom Job Example section |
| How damage is calculated | [Combat System](combat-system.md) -- Damage Pipeline and Armor sections |
| How mood works | [Social System](social-system.md) -- Mood System section |
| How stats combine from multiple sources | [Skills and Stats](skills-stats.md) -- Stat Calculation Pipeline section |
| How to create a custom disease | [Combat System](combat-system.md) -- Hediff System section |
| How to add a custom need bar | [Needs System](needs-system.md) -- Custom Need Implementation section |
| How raids and group behavior work | [AI and Behavior](ai-behavior.md) -- Lord System section |
| How to add a custom interaction | [Social System](social-system.md) -- Practical Examples section |
| How traits modify gameplay | [Skills and Stats](skills-stats.md) -- Trait System section |
