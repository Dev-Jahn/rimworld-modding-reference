# RimWorld Def System

## Overview

The Def (Definition) system is RimWorld's data-driven content architecture. Defs are XML blueprints that define all game content -- items, buildings, creatures, recipes, research, biomes, and more. They separate data from code, allowing content to be modified via XML without recompilation.

As the modding community puts it: "Defs are recipes, NOT a dish." A `ThingDef` describes what a gun is (cost, damage, range), while C# code handles how it behaves (firing mechanics, rendering).

## Def Base Class

All definition types inherit from the `Def` base class:

```csharp
public class Def : Editable
{
    // Core identity
    public string defName;                // Unique identifier (e.g., "Gun_Revolver")
    public string label;                  // Human-readable name (e.g., "revolver")
    public string description;            // In-game description text

    // Metadata
    public ushort shortHash;              // Auto-assigned numeric hash
    public ushort index;                  // Index within DefDatabase
    public ModContentPack modContentPack; // Which mod provides this def
    public string fileName;              // Source XML file

    // Extensibility
    public List<DefModExtension> modExtensions;

    // Modding support
    public bool generated;               // True if generated at runtime
    public string debugRandomId;

    // Key methods
    public virtual void ResolveReferences() { }
    public virtual void PostLoad() { }
    public virtual IEnumerable<string> ConfigErrors() { ... }
    public T GetModExtension<T>() where T : DefModExtension { ... }
    public bool HasModExtension<T>() where T : DefModExtension { ... }
}
```

## Complete Def Hierarchy

RimWorld defines dozens of Def subclasses. Here is a comprehensive listing organized by category:

### Core Thing Definitions

| Def Type | Purpose |
|----------|---------|
| `ThingDef` | The most common Def. Defines almost anything visible in-game: pawns, items, buildings, plants, projectiles, filth, motes |
| `ThingCategoryDef` | Hierarchical categories for things (Weapons, Foods, etc.) |
| `ThingStyleDef` | Visual style variants (Ideology) |

### Pawn and Character

| Def Type | Purpose |
|----------|---------|
| `PawnKindDef` | Specific pawn variants (e.g., Pirate, Tribal Warrior) referencing a race ThingDef |
| `BackstoryDef` | Childhood/adulthood backstories with skill modifiers |
| `TraitDef` | Personality traits (Industrious, Pyromaniac, etc.) |
| `GeneDef` | Genetic features for humanlike pawns (Biotech) |
| `XenotypeDef` | Predefined gene packages (Biotech) |
| `EndogenesCategoryDef` | Endogene categorization (Biotech) |

### Needs, Thoughts, and Mood

| Def Type | Purpose |
|----------|---------|
| `NeedDef` | Pawn needs (Food, Rest, Joy, etc.) |
| `ThoughtDef` | Mood modifiers from events/conditions |
| `MemoryThoughtHandler` | (Internal) Manages memory-based thoughts |
| `MentalStateDef` | Mental breaks (Berserk, Sad Wander, etc.) |
| `MentalBreakDef` | Break triggers and thresholds |
| `InspirationDef` | Positive mental states (Inspired Creativity, etc.) |

### Work, Jobs, and AI

| Def Type | Purpose |
|----------|---------|
| `WorkTypeDef` | Work categories (Construction, Mining, Cooking) |
| `WorkGiverDef` | Specific work tasks within a WorkType |
| `JobDef` | Atomic actions (Haul, Cook, Build, Attack) |
| `DutyDef` | Lord-assigned duties for group behaviors |
| `ThinkTreeDef` | AI decision trees for pawn behavior |
| `ThinkNodeDef` | Individual nodes in think trees |

### Crafting and Economy

| Def Type | Purpose |
|----------|---------|
| `RecipeDef` | Crafting/surgery recipes with ingredients and products |
| `ResearchProjectDef` | Research projects with costs and prerequisites |
| `ResearchTabDef` | Tabs in the research UI |
| `StuffCategoryDef` | Material categories (Metallic, Woody, Stony, Fabric) |

### Combat

| Def Type | Purpose |
|----------|---------|
| `DamageDef` | Damage types (Cut, Blunt, Burn, etc.) |
| `DamageArmorCategoryDef` | Armor categories (Sharp, Blunt, Heat) |
| `ToolCapacityDef` | Melee attack capabilities (Bite, Slash, Blunt) |
| `ManeuverDef` | Links ToolCapacity to DamageDef for attacks |
| `VerbPropertiesDef` | Weapon verb properties (unused standalone, embedded in ThingDef) |

### Health

| Def Type | Purpose |
|----------|---------|
| `HediffDef` | Health conditions (injuries, diseases, prosthetics, implants, buffs) |
| `HediffGiverSetDef` | Sets of hediff-giving conditions |
| `RecordDef` | Pawn lifetime statistics (kills, meals eaten, etc.) |
| `BodyDef` | Body structure definitions (Human, Animal) |
| `BodyPartDef` | Individual body parts |
| `BodyPartGroupDef` | Groups of body parts (for apparel coverage) |
| `LifeStageDef` | Age-based life stages (Baby, Child, Teenager, Adult) |

### World and Biomes

| Def Type | Purpose |
|----------|---------|
| `BiomeDef` | Biome definitions with terrain, flora, fauna |
| `TerrainDef` | Terrain/flooring types |
| `RiverDef` | River types |
| `RoadDef` | Road types |
| `HillinessUtility` | (Enum, not Def) Terrain elevation |
| `WorldObjectDef` | World map objects (settlements, sites) |
| `SitePartDef` | Parts composing world sites |

### Factions and Ideology

| Def Type | Purpose |
|----------|---------|
| `FactionDef` | Faction templates |
| `PreceptDef` | Ideology precepts (Biotech/Ideology) |
| `IssueDef` | Issues that precepts address |
| `MemeDef` | Core memes for ideology creation |
| `RitualPatternDef` | Ritual templates |
| `RitualObligationDef` | Ritual obligations |

### Events and Storyteller

| Def Type | Purpose |
|----------|---------|
| `IncidentDef` | Random events (raids, traders, weather) |
| `IncidentCategoryDef` | Event categories |
| `StorytellerDef` | AI storyteller definitions |
| `DifficultyDef` | Difficulty settings |
| `GameConditionDef` | Map-wide conditions (toxic fallout, eclipse) |

### Interactions and Social

| Def Type | Purpose |
|----------|---------|
| `InteractionDef` | Social interactions between pawns |
| `RulePackDef` | Text generation rules for names, art descriptions |

### UI and Miscellaneous

| Def Type | Purpose |
|----------|---------|
| `MainButtonDef` | Bottom menu bar buttons |
| `DesignationDef` | Player designations (Mine, Chop, Haul) |
| `DesignationCategoryDef` | Architect menu categories |
| `ConceptDef` | Learning helper / tutorial concepts |
| `KeyBindingDef` | Keyboard shortcuts |
| `KeyBindingCategoryDef` | Shortcut categories |
| `SoundDef` | Sound effects and ambient audio |
| `SongDef` | Music tracks |
| `EffecterDef` | Visual effects (sparks, smoke, etc.) |
| `FleckDef` | Lightweight visual particles (1.3+) |
| `StatDef` | Stats (MoveSpeed, WorkSpeed, ArmorRating) |
| `StatCategoryDef` | Stat display categories |
| `AbilityDef` | Abilities (psycasts, gene abilities) |
| `SkillDef` | Pawn skills (Shooting, Melee, Construction, etc.) |
| `QuestScriptDef` | Quest generation scripts |
| `LetterDef` | Notification letter types |

### Abilities and Psycasts

| Def Type | Purpose |
|----------|---------|
| `AbilityDef` | Ability definitions (casting, effects) |
| `AbilityGroupDef` | Ability grouping |
| `PsychicRitualDef` | Psychic ritual definitions |

## DefDatabase\<T\>

`DefDatabase<T>` is a static generic class that stores all loaded Defs of a given type:

```csharp
public static class DefDatabase<T> where T : Def, new()
{
    // All defs of type T
    private static List<T> defsList;

    // Access methods
    public static T GetNamed(string defName, bool errorOnFail = true);
    public static T GetNamedSilentFail(string defName);
    public static T GetByShortHash(ushort shortHash);
    public static T GetRandom();

    // Enumeration
    public static IEnumerable<T> AllDefs { get; }
    public static List<T> AllDefsListForReading { get; }
    public static int DefCount { get; }

    // Lifecycle
    public static void Add(T def);
    public static void Remove(T def);
    public static void Clear();
    public static void ResolveAllReferences();
    public static void ErrorCheckAllDefs();
}
```

### Usage Examples

```csharp
// Look up a specific def
ThingDef steelDef = DefDatabase<ThingDef>.GetNamed("Steel");
ThingDef gunDef = ThingDefOf.Gun_Revolver;  // Via DefOf (faster)

// Iterate all defs of a type
foreach (RecipeDef recipe in DefDatabase<RecipeDef>.AllDefs)
{
    if (recipe.products.Any(p => p.thingDef == ThingDefOf.ComponentIndustrial))
        Log.Message($"Recipe produces components: {recipe.defName}");
}

// Safe lookup (returns null instead of error)
ThingDef maybeDef = DefDatabase<ThingDef>.GetNamedSilentFail("MyCustomThing");
```

## XML Loading Pipeline

The complete pipeline from XML files on disk to usable Defs in memory:

### Stage 1: Mod Discovery and Loading

```
LoadedModManager.LoadAllActiveMods()
  → For each active mod:
      1. Read About.xml for metadata
      2. Load assemblies from Assemblies/ folder
      3. Run Mod constructors
      4. Collect Defs/ XML files
      5. Collect Patches/ XML files
```

### Stage 2: XML Parsing

```
1. All Defs/ XML files are parsed into XmlDocument objects
2. RimWorld combines all Def XML into one massive virtual document
3. Patch operations are applied (from Patches/ folders)
4. Resulting XML is deserialized into Def objects
```

### Stage 3: Cross-Reference Resolution

```
DirectXmlCrossRefLoader.ResolveAllWantedCrossReferences()
  → Phase 1 (Silent): Best-effort resolution, no errors logged
  → DefOfHelper.RebindAllDefOfs()  (early binding)
  → Phase 2 (LogErrors): Final resolution, errors logged
  → DefOfHelper.RebindAllDefOfs()  (final binding)
```

Cross-references are fields in Defs that reference other Defs by `defName`. For example, a `RecipeDef` references `ThingDef` objects for its ingredients. The cross-ref loader converts string defNames into actual object references.

### Stage 4: Reference Resolution

```
DefDatabase<T>.ResolveAllReferences()
  → For each Def, calls def.ResolveReferences()
  → Defs can compute derived values, validate data, etc.
```

### Stage 5: Implied Def Generation

```
DefGenerator.GenerateImpliedDefs_PreResolve()
  → Generates meat/leather/corpse Defs for animals
  → Generates blueprint/frame Defs for buildings
  → Generates implied recipes

DefGenerator.GenerateImpliedDefs_PostResolve()
  → Additional generation after references resolved
```

### Stage 6: Finalization

```
ShortHashGiver.GiveAllShortHashes()
  → Assigns compact numeric IDs to all Defs

StaticConstructorOnStartupUtility.CallAll()
  → Runs [StaticConstructorOnStartup] classes
  → Textures, materials loaded here
```

## Def Inheritance (XML)

### Abstract Defs

Abstract Defs serve as templates that are never instantiated in-game:

```xml
<!-- Abstract base -- NOT created in game -->
<ThingDef Abstract="True" Name="BaseGun">
    <thingClass>ThingWithComps</thingClass>
    <category>Item</category>
    <useHitPoints>true</useHitPoints>
    <selectable>true</selectable>
    <equipmentType>Primary</equipmentType>
    <techLevel>Industrial</techLevel>
</ThingDef>
```

### ParentName Inheritance

Concrete Defs inherit from abstract parents via `ParentName`:

```xml
<!-- Inherits all fields from BaseGun -->
<ThingDef ParentName="BaseGun">
    <defName>Gun_Revolver</defName>
    <label>revolver</label>
    <description>An ancient pattern six-shot revolver.</description>
    <!-- Only specify fields that differ from parent -->
    <statBases>
        <MarketValue>150</MarketValue>
        <RangedWeapon_Cooldown>1.6</RangedWeapon_Cooldown>
    </statBases>
</ThingDef>
```

### Multi-Level Inheritance Chains

```xml
<ThingDef Abstract="True" Name="BaseWeapon">
    <!-- Foundation for all weapons -->
</ThingDef>

<ThingDef Abstract="True" Name="BaseGun" ParentName="BaseWeapon">
    <!-- Gun-specific defaults -->
</ThingDef>

<ThingDef Abstract="True" Name="BaseMakeableGun" ParentName="BaseGun">
    <!-- Adds crafting recipe, stuff categories -->
</ThingDef>

<ThingDef ParentName="BaseMakeableGun">
    <defName>Gun_BoltActionRifle</defName>
    <!-- Concrete gun definition -->
</ThingDef>
```

### Key Rules

1. **`Name`** attribute identifies a Def for inheritance (not the same as `defName`)
2. **`ParentName`** references a parent's `Name` attribute
3. **`Abstract="True"`** marks a Def as template-only (won't appear in-game)
4. Child Defs inherit ALL fields from parents; only override what differs
5. **List fields append** rather than replace when inherited
6. Use `Inherit="False"` on a child tag to suppress inheritance for that field:

```xml
<ThingDef ParentName="BaseGun">
    <defName>Gun_Special</defName>
    <comps Inherit="False">
        <!-- Start with empty comps, don't inherit parent's -->
        <li Class="CompProperties_Forbiddable"/>
    </comps>
</ThingDef>
```

### Best Practices

- Inherit from the furthest point in the chain (most specific parent)
- Never duplicate vanilla abstract Defs in your mod -- inherit from them
- Prefix your abstract Names with your mod name to avoid conflicts: `Name="MyMod_BaseWeapon"`
- Abstract Defs without `defName` won't generate errors about missing defNames

## DefModExtension System

`DefModExtension` allows mods to attach custom static data to any Def without subclassing:

### Defining an Extension

```csharp
public class MyModExtension : DefModExtension
{
    public float customValue = 1.0f;
    public bool enableFeature = false;
    public List<string> tags = new List<string>();

    // Optional validation
    public override IEnumerable<string> ConfigErrors()
    {
        if (customValue < 0)
            yield return "customValue must be non-negative";
    }
}
```

### Attaching via XML

```xml
<ThingDef ParentName="BaseMelee">
    <defName>MeleeWeapon_Custom</defName>
    <label>custom sword</label>
    <modExtensions>
        <li Class="MyNamespace.MyModExtension">
            <customValue>2.5</customValue>
            <enableFeature>true</enableFeature>
            <tags>
                <li>magic</li>
                <li>rare</li>
            </tags>
        </li>
    </modExtensions>
</ThingDef>
```

### Attaching via Patch (to existing Defs)

```xml
<Operation Class="PatchOperationAddModExtension">
    <xpath>/Defs/ThingDef[defName="MeleeWeapon_Gladius"]</xpath>
    <value>
        <li Class="MyNamespace.MyModExtension">
            <customValue>1.5</customValue>
        </li>
    </value>
</Operation>
```

### Accessing in Code

```csharp
// Check and retrieve
if (thing.def.HasModExtension<MyModExtension>())
{
    MyModExtension ext = thing.def.GetModExtension<MyModExtension>();
    float val = ext.customValue;
}

// Works on any Def type
BiomeDef biome = ...;
var biomeExt = biome.GetModExtension<MyBiomeExtension>();
```

### Advantages and Limitations

**Advantages:**
- No Def subclassing needed
- Compatible with save files (data is on the Def, not instance)
- Compatible with other mods
- Works on any Def type
- No ThingComp overhead

**Limitations:**
- Static and global (shared across all instances of that Def)
- Cannot save/load per-instance state
- The extension doesn't know which Def it belongs to
- Only works on Defs (not on Things directly)

## DefOf Pattern

The `[DefOf]` attribute enables compile-time references to specific Defs:

```csharp
[DefOf]
public static class MyDefOf
{
    // Field names MUST match defName values exactly
    public static ThingDef Gun_Revolver;
    public static ThingDef Steel;
    public static RecipeDef Make_ComponentIndustrial;

    // For optional defs (from other mods)
    [MayRequire("author.modpackageid")]
    public static ThingDef SomeModThing;

    // Static constructor called by engine
    static MyDefOf()
    {
        DefOfHelper.EnsureInitializedInCtor(typeof(MyDefOf));
    }
}
```

Fields in `[DefOf]` classes are automatically populated during `DefOfHelper.RebindAllDefOfs()`. This is faster than `DefDatabase<T>.GetNamed()` because lookup happens once at startup.

## Patch Operations

Patch operations modify Defs from other mods or Core without overwriting the entire Def:

### File Structure

```xml
<!-- Patches/ folder, any .xml filename -->
<?xml version="1.0" encoding="utf-8"?>
<Patch>
    <Operation Class="PatchOperationReplace">
        <xpath>/Defs/ThingDef[defName="Gun_Revolver"]/statBases/MarketValue</xpath>
        <value>
            <MarketValue>200</MarketValue>
        </value>
    </Operation>
</Patch>
```

### Available Operations

| Operation | Description |
|-----------|-------------|
| `PatchOperationAdd` | Adds child node(s) to the selected node |
| `PatchOperationInsert` | Adds sibling node(s) next to the selected node |
| `PatchOperationRemove` | Removes the selected node entirely |
| `PatchOperationReplace` | Replaces the selected node with new content |
| `PatchOperationAttributeAdd` | Adds an XML attribute (fails if already present) |
| `PatchOperationAttributeSet` | Sets an XML attribute (adds or overwrites) |
| `PatchOperationAttributeRemove` | Removes an XML attribute |
| `PatchOperationSetName` | Changes the tag name of a node |
| `PatchOperationAddModExtension` | Adds a DefModExtension to a Def |
| `PatchOperationSequence` | Executes multiple operations in order; aborts on failure |
| `PatchOperationTest` | Tests if an xpath matches any elements (for conditional logic) |
| `PatchOperationConditional` | Runs different operations based on xpath match |
| `PatchOperationFindMod` | Conditional patch based on whether a mod is loaded |

### XPath Selector Examples

```xml
<!-- Select by defName -->
<xpath>/Defs/ThingDef[defName="Steel"]</xpath>

<!-- Select by abstract Name -->
<xpath>/Defs/ThingDef[@Name="BaseMakeableGun"]</xpath>

<!-- Select nested elements -->
<xpath>/Defs/ThingDef[defName="Pawn_Human"]/race/body</xpath>

<!-- Select by child content -->
<xpath>/Defs/RecipeDef[defName="Make_Steel"]/ingredients/li/filter/thingDefs/li[text()="IronOre"]</xpath>

<!-- Select all ThingDefs with a specific category -->
<xpath>/Defs/ThingDef[category="Building"]</xpath>

<!-- Wildcard for any Def type -->
<xpath>/Defs/*/defName[text()="SomeDef"]/..</xpath>
```

### PatchOperationSequence Example

```xml
<Operation Class="PatchOperationSequence">
    <success>Always</success>
    <operations>
        <!-- Only runs second operation if first xpath matches -->
        <li Class="PatchOperationTest">
            <xpath>/Defs/ThingDef[defName="Gun_Revolver"]</xpath>
            <success>Normal</success>
        </li>
        <li Class="PatchOperationReplace">
            <xpath>/Defs/ThingDef[defName="Gun_Revolver"]/statBases/MarketValue</xpath>
            <value>
                <MarketValue>300</MarketValue>
            </value>
        </li>
    </operations>
</Operation>
```

### PatchOperationFindMod Example

```xml
<Operation Class="PatchOperationFindMod">
    <mods>
        <li>Combat Extended</li>
    </mods>
    <match Class="PatchOperationReplace">
        <!-- Applied only if Combat Extended is active -->
        <xpath>/Defs/ThingDef[defName="Gun_Revolver"]/verbs/li/range</xpath>
        <value><range>30</range></value>
    </match>
    <nomatch Class="PatchOperationReplace">
        <!-- Applied if Combat Extended is NOT active -->
        <xpath>/Defs/ThingDef[defName="Gun_Revolver"]/verbs/li/range</xpath>
        <value><range>26</range></value>
    </nomatch>
</Operation>
```

## Runtime Def Injection

Defs can be created and added at runtime in C# code, typically in `[StaticConstructorOnStartup]` static constructors:

```csharp
[StaticConstructorOnStartup]
public static class DefInjector
{
    static DefInjector()
    {
        // Create a new ThingDef at runtime
        ThingDef myDef = new ThingDef
        {
            defName = "MyRuntimeThing",
            label = "runtime thing",
            thingClass = typeof(ThingWithComps),
            category = ThingCategory.Item,
        };

        // Add to database
        DefDatabase<ThingDef>.Add(myDef);

        // Modify existing defs
        ThingDef steel = ThingDefOf.Steel;
        steel.stackLimit = 999;

        // Add recipes to buildings
        ThingDef workbench = DefDatabase<ThingDef>.GetNamed("TableMachining");
        workbench.recipes.Add(myNewRecipeDef);
    }
}
```

### Caution

- Runtime def injection bypasses normal validation
- Must be done at the right time (`[StaticConstructorOnStartup]` or later)
- Changes persist until the game is restarted
- Cross-reference resolution won't run on runtime defs automatically
- Call `def.ResolveReferences()` and `def.PostLoad()` manually if needed

## Custom Def Classes

You can define entirely new Def types:

```csharp
// C# definition
public class DialogueDef : Def
{
    public string speakerName;
    public List<string> lines;
    public float priority = 1.0f;

    public override void ResolveReferences()
    {
        base.ResolveReferences();
        // Validate or compute derived values
    }

    public override IEnumerable<string> ConfigErrors()
    {
        foreach (var err in base.ConfigErrors())
            yield return err;
        if (lines.NullOrEmpty())
            yield return "DialogueDef must have at least one line";
    }
}
```

```xml
<!-- XML usage -->
<DialogueDef>
    <defName>Greeting_Friendly</defName>
    <label>friendly greeting</label>
    <speakerName>Colonist</speakerName>
    <lines>
        <li>Hello there!</li>
        <li>Good to see you!</li>
    </lines>
    <priority>2.0</priority>
</DialogueDef>
```

Access via `DefDatabase<DialogueDef>.GetNamed("Greeting_Friendly")` or through a `[DefOf]` class.

## MayRequire Attribute

For cross-mod compatibility, `MayRequire` allows optional Def references:

```xml
<!-- In XML: optional reference to a def from another mod -->
<comps>
    <li Class="CompProperties_Drug" MayRequire="user.modid">
        <chemical>MyCustomChemical</chemical>
    </li>
</comps>
```

```csharp
// In DefOf classes
[DefOf]
public static class MyDefOf
{
    [MayRequire("ludeon.rimworld.ideology")]
    public static PreceptDef MyIdeologyPrecept;
    // Will be null if Ideology DLC is not active
}
```

The `MayRequire` attribute takes a mod's `packageId` and suppresses errors if the referenced content doesn't exist.
