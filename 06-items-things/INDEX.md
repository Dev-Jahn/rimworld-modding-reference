# 06 - Items and Things

Reference documentation for RimWorld's Thing/Item system, covering the core object model and all major item categories relevant to mod development.

## Documents

| Document | Description |
|---|---|
| [thing-system.md](thing-system.md) | Core Thing class hierarchy, ThingDef field reference, ThingComp/CompProperties system, ThingCategory tree, spawning APIs (GenSpawn, ThingMaker), quality system, stuff/material system, and graphic rendering pipeline |
| [items-equipment.md](items-equipment.md) | Weapons (ranged and melee), apparel system (layers, body part groups), Verb system and VerbProperties, Tool system for melee, equipment management (CompEquippable), inventory (ThingOwner, Pawn_InventoryTracker), and quality effects |
| [buildings.md](buildings.md) | Building class hierarchy, BuildingProperties complete reference (beds, turrets, storage, mining, doors, traps, agriculture), blueprint/frame construction pipeline, power system (CompPowerTrader, CompPowerPlant, PowerNet), workbenches (Building_WorkTable), turret implementation, and custom building creation |
| [crafting-recipes.md](crafting-recipes.md) | RecipeDef complete field reference, ingredient system (IngredientCount, ThingFilter), RecipeWorker and custom crafting logic, Bill system (Bill_Production, BillStack, BillRepeatMode), research prerequisites (ResearchProjectDef), workbench integration patterns, and quality factors in crafting |
| [drugs-consumables.md](drugs-consumables.md) | Drug system architecture, IngestibleProperties reference, ingestion outcome doers, CompDrug addiction/tolerance configuration, ChemicalDef, NeedDef for addiction, tolerance mechanics, overdose system, drug policy system, food/consumable items, and step-by-step custom drug creation guide |

## Key Concepts

### Thing System Architecture

RimWorld uses a layered definition-instance pattern:

- **ThingDef** (XML) defines the template/blueprint -- analogous to a class definition
- **Thing** (C# runtime) is an instance of that definition -- analogous to an object
- **CompProperties** (XML) defines component configuration
- **ThingComp** (C# runtime) provides modular behavior attached to Things

### Class Hierarchy at a Glance

```
Thing
  +-- ThingWithComps (supports component system)
        +-- Building (constructed structures)
        +-- Pawn (living creatures)
        +-- Apparel (wearable items)
        +-- MinifiedThing (packaged buildings)
        +-- Corpse, UnfinishedThing
```

### Common Patterns for Modders

1. **Adding a simple item**: Define a ThingDef with `category=Item`, add `CompProperties_Quality` for quality support.
2. **Adding a weapon**: Inherit from `BaseMakeableGun` or `BaseMeleeWeapon_Sharp`; define projectile + verb (ranged) or tools (melee).
3. **Adding apparel**: Inherit from `ApparelMakeableBase`; configure `bodyPartGroups` and `layers` in `<apparel>`.
4. **Adding a building**: Inherit from `BuildingBase`; add comps for power, flickable, breakdownable as needed.
5. **Adding a workbench**: Use `Building_WorkTable` as thingClass; add `ITab_Bills`, recipes, and a `WorkGiverDef`.
6. **Adding a drug**: Create interconnected ChemicalDef, NeedDef, ThingDef (with CompDrug), and HediffDefs for high/tolerance/addiction.
7. **Adding a crafting recipe**: Use standalone `RecipeDef` or the `recipeMaker` shorthand inside a ThingDef.

### Related Sections

- **[01-rimworld-core](../01-rimworld-core/)** -- Core engine concepts (Defs, Map, ticking)
- **[02-modding-fundamentals](../02-modding-fundamentals/)** -- XML structure, Harmony patching, mod setup
- **[03-gameplay-systems](../03-gameplay-systems/)** -- Hediffs, needs, mental states, jobs
