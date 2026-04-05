# Thing System

This document covers RimWorld's core Thing system -- the foundational object model for every physical entity in the game including items, buildings, pawns, plants, projectiles, and more.

## Thing Class Hierarchy

RimWorld uses a layered class hierarchy rooted in the `Thing` class. Understanding this hierarchy is essential for choosing the right base class when creating custom content.

```
Entity (abstract)
  |
  Thing
  |--- ThingWithComps
  |       |--- Building
  |       |       |--- Building_WorkTable
  |       |       |--- Building_Bed
  |       |       |--- Building_Door
  |       |       |--- Building_TurretGun
  |       |       |--- Building_Storage
  |       |       |--- Building_Art
  |       |       |--- Building_Grave
  |       |       |--- Building_NutrientPasteDispenser
  |       |       |--- Frame
  |       |       |--- Blueprint
  |       |
  |       |--- Pawn
  |       |--- Apparel
  |       |--- MinifiedThing
  |       |--- UnfinishedThing
  |       |--- Corpse
  |
  |--- Filth
  |--- Mote
  |--- Gas
  |--- Plant
  |--- Projectile
```

### Key Class Descriptions

| Class | Purpose |
|---|---|
| `Thing` | Base class for all physical entities. Holds position, map, def reference, hit points, stuff type. |
| `ThingWithComps` | Extends Thing with the ThingComp component system. Nearly all modded things inherit from this. |
| `Building` | Base class for all constructed structures. Adds building-specific logic (deconstruction, repair, terrain interaction). |
| `Pawn` | Represents living creatures (colonists, animals, mechanoids). Extremely complex with many subsystems. |
| `Apparel` | Wearable items. Manages wear-over-time, body coverage, and layer stacking. |
| `Filth` | Non-interactive visual debris (blood, dirt, vomit). Lightweight and auto-cleaned. |
| `Mote` | Visual-only particles (dust, sparks, symbols). No game logic, purely cosmetic. |
| `Projectile` | Moving objects fired by verbs (bullets, arrows, rockets). |

### Thing vs. ThingWithComps

The critical distinction is that `ThingWithComps` supports the component system (ThingComps), while plain `Thing` does not. In practice, nearly every modded entity uses `ThingWithComps` or one of its subclasses. You only use bare `Thing` for extremely simple objects that need no extensibility.

```csharp
// Thing provides core identity
public class Thing : Entity
{
    public ThingDef def;           // The XML definition
    public int thingIDNumber;      // Unique runtime ID
    public int stackCount = 1;
    public int HitPoints;
    public ThingDef Stuff;         // Material (wood, steel, etc.)
    public Faction factionInt;
    
    // Core lifecycle
    public virtual void SpawnSetup(Map map, bool respawningAfterLoad) { }
    public virtual void DeSpawn(DestroyMode mode = DestroyMode.Vanish) { }
    public virtual void Destroy(DestroyMode mode = DestroyMode.Vanish) { }
    public virtual void ExposeData() { }  // Serialization
    public virtual void Tick() { }
    public virtual void TickRare() { }    // Every 250 ticks
    public virtual void TickLong() { }    // Every 2000 ticks
    public virtual void Draw() { }
    
    // Damage system
    public virtual void PreApplyDamage(ref DamageInfo dinfo, out bool absorbed) { }
    public virtual void PostApplyDamage(DamageInfo dinfo, float totalDamageDealt) { }
    
    // Interaction
    public virtual IEnumerable<Gizmo> GetGizmos() { }
    public virtual IEnumerable<FloatMenuOption> GetFloatMenuOptions(Pawn selPawn) { }
    public virtual string GetInspectString() { }
}
```

## ThingDef -- The XML Definition

`ThingDef` is the most central Def type in RimWorld. It defines the blueprint/template from which `Thing` instances are created at runtime. Think of ThingDef as a class definition and Thing as an instance of that class.

### Major ThingDef Fields

Organized by category, these are the most important fields available in ThingDef XML:

#### Identity and Classification

```xml
<ThingDef>
  <defName>MyCustomItem</defName>           <!-- Unique identifier -->
  <label>custom item</label>                <!-- Display name -->
  <description>A custom item.</description> <!-- Tooltip text -->
  <thingClass>ThingWithComps</thingClass>   <!-- C# class to instantiate -->
  <category>Item</category>                 <!-- ThingCategory enum -->
  <tickerType>Normal</tickerType>           <!-- None, Normal, Rare, Long -->
</ThingDef>
```

The `category` field uses the `ThingCategory` enum:

| Value | Usage |
|---|---|
| `Item` | Portable objects (weapons, apparel, resources, drugs) |
| `Building` | Structures (walls, furniture, workbenches, turrets) |
| `Pawn` | Living creatures |
| `Plant` | Growable vegetation |
| `Projectile` | Fired objects |
| `Ethereal` | Motes, gas, and other non-physical entities |
| `Filth` | Ground debris |
| `Attachment` | Attached visual effects |

#### Physical Properties

```xml
<statBases>
  <MaxHitPoints>100</MaxHitPoints>
  <MarketValue>50</MarketValue>
  <Mass>1.5</Mass>
  <Flammability>0.7</Flammability>
  <Beauty>0</Beauty>
  <WorkToMake>3000</WorkToMake>
  <DeteriorationRate>1</DeteriorationRate>
</statBases>
<stackLimit>75</stackLimit>           <!-- Max items per stack -->
<size>(1,1)</size>                    <!-- Footprint for buildings -->
<useHitPoints>true</useHitPoints>
<destroyable>true</destroyable>
<rotatable>true</rotatable>
<smallVolume>false</smallVolume>      <!-- true = 0.1 volume, false = 1.0 -->
<fillPercent>0.40</fillPercent>       <!-- Cover percentage (0.0 to 1.0) -->
```

#### Visuals (GraphicData)

```xml
<graphicData>
  <texPath>Things/Item/MyItem</texPath>
  <graphicClass>Graphic_Single</graphicClass>
  <shaderType>CutoutComplex</shaderType>
  <color>(0.8, 0.7, 0.5)</color>
  <colorTwo>(1.0, 1.0, 1.0)</colorTwo>
  <drawSize>(1.0, 1.0)</drawSize>
  <shadowData>
    <volume>(0.3, 0.4, 0.3)</volume>
    <offset>(0, 0, -0.1)</offset>
  </shadowData>
</graphicData>
<drawerType>MapMeshOnly</drawerType>  <!-- MapMeshOnly, RealtimeOnly, MapMeshAndRealTime -->
<drawDamagedOverlay>true</drawDamagedOverlay>
<castEdgeShadows>false</castEdgeShadows>
<altitudeLayer>Item</altitudeLayer>
```

#### Hauling, Storage, and Trade

```xml
<alwaysHaulable>true</alwaysHaulable>
<designateHaulable>true</designateHaulable>
<stealable>true</stealable>
<tradeability>All</tradeability>      <!-- None, Buyable, Sellable, All -->
<tradeTags>
  <li>ExoticMisc</li>
</tradeTags>
<thingCategories>
  <li>Manufactured</li>
</thingCategories>
<thingSetMakerTags>
  <li>RewardStandardQualitySuper</li>
</thingSetMakerTags>
```

#### Sub-Property Blocks

ThingDef contains several sub-property blocks that are only relevant for specific categories:

| Field | Type | Purpose |
|---|---|---|
| `building` | `BuildingProperties` | All building-specific settings (beds, turrets, mining, doors) |
| `apparel` | `ApparelProperties` | Apparel layer/body part coverage |
| `ingestible` | `IngestibleProperties` | Food and drug ingestion settings |
| `race` | `RaceProperties` | Pawn species configuration |
| `plant` | `PlantProperties` | Growable plant settings |
| `projectile` | `ProjectileProperties` | Projectile behavior (damage, speed) |
| `stuffProps` | `StuffProperties` | Material/stuff definitions |
| `filth` | `FilthProperties` | Filth appearance and cleanup |
| `gas` | `GasProperties` | Gas behavior |
| `mote` | `MoteProperties` | Mote visual behavior |
| `skyfaller` | `SkyfallerProperties` | Drop pod/meteor behavior |

#### Combat Properties

```xml
<verbs>                              <!-- Ranged attack definitions -->
  <li>
    <verbClass>Verb_Shoot</verbClass>
    <defaultProjectile>Bullet_MyGun</defaultProjectile>
    <warmupTime>1.2</warmupTime>
    <range>25.9</range>
    <burstShotCount>3</burstShotCount>
    <ticksBetweenBurstShots>12</ticksBetweenBurstShots>
    <soundCast>Shot_ChargeRifle</soundCast>
    <muzzleFlashScale>9</muzzleFlashScale>
  </li>
</verbs>
<tools>                              <!-- Melee attack definitions -->
  <li>
    <label>stock</label>
    <capacities>
      <li>Blunt</li>
    </capacities>
    <power>9</power>
    <cooldownTime>2</cooldownTime>
  </li>
</tools>
<weaponTags>
  <li>IndustrialGunAdvanced</li>
</weaponTags>
<equipmentType>Primary</equipmentType>
<equippedAngleOffset>45</equippedAngleOffset>
```

## ThingComp and CompProperties System

The ThingComp system is RimWorld's primary extensibility mechanism. It follows a composition pattern where behaviors are attached to Things as modular components rather than through inheritance.

### Architecture

```
ThingDef (XML)                         Thing (Runtime)
  |                                      |
  comps: List<CompProperties>  --->  ThingWithComps
    |--- CompProperties_Power             |--- comps: List<ThingComp>
    |--- CompProperties_Flickable               |--- CompPowerTrader
    |--- CompProperties_Glower                  |--- CompFlickable
                                                |--- CompGlower
```

**CompProperties** stores constant/configuration data defined in XML. **ThingComp** stores runtime state and implements behavior.

### Creating a Custom ThingComp

#### Step 1: Define CompProperties (configuration)

```csharp
public class CompProperties_HeatEmitter : CompProperties
{
    public float heatPerSecond = 10f;
    public float maxTemperature = 100f;
    public bool requiresPower = true;
    
    public CompProperties_HeatEmitter()
    {
        // REQUIRED: Tell RimWorld which comp class to instantiate
        this.compClass = typeof(CompHeatEmitter);
    }
}
```

#### Step 2: Define ThingComp (behavior)

```csharp
public class CompHeatEmitter : ThingComp
{
    // Typed access to our CompProperties
    public CompProperties_HeatEmitter Props
        => (CompProperties_HeatEmitter)this.props;
    
    private float currentHeat;
    
    // Called after the thing is spawned on the map
    public override void PostSpawnSetup(bool respawningAfterLoad)
    {
        base.PostSpawnSetup(respawningAfterLoad);
        if (!respawningAfterLoad)
            currentHeat = 0f;
    }
    
    // Called every tick (or CompTickRare for TickerType.Rare)
    public override void CompTick()
    {
        base.CompTick();
        if (Props.requiresPower)
        {
            var power = parent.TryGetComp<CompPowerTrader>();
            if (power == null || !power.PowerOn) return;
        }
        currentHeat = Mathf.Min(currentHeat + Props.heatPerSecond / 60f,
                                Props.maxTemperature);
    }
    
    // Serialization for save/load
    public override void PostExposeData()
    {
        base.PostExposeData();
        Scribe_Values.Look(ref currentHeat, "currentHeat", 0f);
    }
    
    // Add info to inspection panel
    public override string CompInspectStringExtra()
    {
        return $"Current heat: {currentHeat:F1}C";
    }
    
    // Add UI buttons when selected
    public override IEnumerable<Gizmo> CompGetGizmosExtra()
    {
        yield return new Command_Action
        {
            defaultLabel = "Reset Heat",
            action = () => currentHeat = 0f
        };
    }
}
```

#### Step 3: Add to ThingDef XML

```xml
<ThingDef ParentName="BuildingBase">
  <defName>HeatEmitterBuilding</defName>
  <thingClass>Building</thingClass>
  <comps>
    <li Class="MyMod.CompProperties_HeatEmitter">
      <heatPerSecond>15</heatPerSecond>
      <maxTemperature>200</maxTemperature>
      <requiresPower>true</requiresPower>
    </li>
    <li Class="CompProperties_Power">
      <compClass>CompPowerTrader</compClass>
      <basePowerConsumption>100</basePowerConsumption>
    </li>
    <li Class="CompProperties_Flickable"/>
  </comps>
</ThingDef>
```

### All Overridable ThingComp Methods

These are automatically called by `ThingWithComps` at the appropriate lifecycle points:

| Method | When Called |
|---|---|
| `PostSpawnSetup(bool respawningAfterLoad)` | After the parent Thing is placed on the map |
| `PostDeSpawn(Map map)` | After the parent is removed from the map |
| `PostDestroy(DestroyMode mode, Map previousMap)` | After the parent is destroyed |
| `PostExposeData()` | During save/load serialization |
| `CompTick()` | Every game tick (TickerType.Normal) |
| `CompTickRare()` | Every 250 ticks (TickerType.Rare) |
| `CompTickLong()` | Every 2000 ticks (TickerType.Long) |
| `PostDraw()` | After the parent renders |
| `PostDrawExtraSelectionOverlays()` | When the parent is selected |
| `PostPrintOnto(SectionLayer layer)` | During map mesh generation |
| `CompGetGizmosExtra()` | Collecting UI buttons for selection panel |
| `CompInspectStringExtra()` | Collecting text for inspection panel |
| `CompFloatMenuOptions(Pawn selPawn)` | Collecting right-click menu options |
| `PostPreApplyDamage(ref DamageInfo dinfo, out bool absorbed)` | Before damage is applied |
| `PostPostApplyDamage(DamageInfo dinfo, float totalDamageDealt)` | After damage is applied |
| `PreAbsorbStack(Thing otherStack, int count)` | Before merging stacks |
| `PostSplitOff(Thing piece)` | After splitting a stack |
| `AllowStackWith(Thing other)` | Check if stacking is permitted |
| `TransformLabel(string label)` | Modify the displayed label |
| `GetDescriptionPart()` | Add text to the description |
| `PrePreTraded(TradeAction action, Pawn playerNegotiator, ITrader trader)` | Before a trade occurs |
| `PostIngested(Pawn ingester)` | After a pawn eats/uses the item |
| `Notify_SignalReceived(Signal signal)` | When a signal is broadcast |
| `ReceiveCompSignal(string signal)` | When BroadcastCompSignal is called |

### Important Built-in Comps

| CompProperties Class | ThingComp Class | Purpose |
|---|---|---|
| `CompProperties_Power` | `CompPowerTrader` | Consumes electrical power |
| `CompProperties_Power` | `CompPowerPlant` | Generates electrical power |
| `CompProperties_Flickable` | `CompFlickable` | On/off toggle switch |
| `CompProperties_Glower` | `CompGlower` | Emits light with configurable color and radius |
| `CompProperties_Refuelable` | `CompRefuelable` | Consumes fuel (wood, chemfuel, etc.) |
| `CompProperties_Breakdownable` | `CompBreakdownable` | Can randomly break down, needs repair |
| `CompProperties_Rottable` | `CompRottable` | Degrades over time (food spoilage) |
| `CompProperties_Forbiddable` | `CompForbiddable` | Can be forbidden/unforbidden by player |
| `CompProperties_Quality` | `CompQuality` | Has quality level (awful to legendary) |
| `CompProperties_Art` | `CompArt` | Generates art descriptions and beauty |
| `CompProperties_Drug` | `CompDrug` | Drug addiction/tolerance mechanics |
| `CompProperties_Facility` | `CompFacility` | Links to nearby buildings as a facility bonus |
| `CompProperties_AffectedByFacilities` | `CompAffectedByFacilities` | Receives bonuses from nearby facilities |
| `CompProperties_Explosive` | `CompExplosive` | Explodes when destroyed or triggered |
| `CompProperties_Spawner` | `CompSpawner` | Periodically spawns things |
| `CompProperties_TemperatureRuinable` | `CompTemperatureRuinable` | Ruined by extreme temperatures |
| `CompProperties_Transporter` | `CompTransporter` | Can load things for transport (drop pods) |
| `CompProperties_Styleable` | `CompStyleable` | Supports ideological styles |

### Accessing Comps at Runtime

```csharp
// From a Thing reference
CompPowerTrader power = thing.TryGetComp<CompPowerTrader>();
if (power != null && power.PowerOn)
{
    // Building has power
}

// From within a ThingComp, access sibling comps
CompFlickable flick = this.parent.TryGetComp<CompFlickable>();

// From ThingDef, check if a comp exists
bool hasPower = def.HasComp(typeof(CompPowerTrader));

// Get CompProperties from a ThingDef
CompProperties_Power powerProps = def.GetCompProperties<CompProperties_Power>();
```

## ThingCategory System

ThingCategoryDef defines a hierarchical tree used for organizing items in stockpile filters, trade screens, and storage configuration.

### Vanilla Category Tree (Abbreviated)

```
Root
  +-- Foods
  |     +-- FoodMeals
  |     +-- FoodRaw
  |     +-- MeatRaw
  |     +-- AnimalProductRaw
  |     +-- EggsUnfertilized / EggsFertilized
  +-- Manufactured
  +-- Textiles
  |     +-- Leathers
  |     +-- Wools
  +-- Medicine
  +-- Drugs
  +-- ResourcesRaw
  |     +-- PlantMatter
  |     +-- StoneBlocks
  +-- Items
  |     +-- ItemsArt
  |     +-- BodyParts / BodyPartsNatural / BodyPartsBionic
  |     +-- Neurotrainers
  +-- Weapons
  |     +-- WeaponsMelee
  |     +-- WeaponsRanged
  |     +-- Grenades
  +-- Apparel
  |     +-- Headgear / ArmorHeadgear
  |     +-- ApparelArmor
  |     +-- ApparelUtility
  +-- Buildings (for minified buildings)
  +-- Chunks
  +-- Corpses
```

### Assigning a ThingCategory

```xml
<ThingDef>
  <defName>MyResource</defName>
  <thingCategories>
    <li>Manufactured</li>
  </thingCategories>
</ThingDef>
```

### Creating Custom Categories

```xml
<ThingCategoryDef>
  <defName>MyModItems</defName>
  <label>my mod items</label>
  <parent>Root</parent>  <!-- Parent category in the tree -->
</ThingCategoryDef>
```

## Thing Spawning

### ThingMaker

`ThingMaker` is the factory class for creating Thing instances from ThingDefs. It handles initialization, stuff assignment, and post-creation callbacks.

```csharp
// Basic creation
Thing item = ThingMaker.MakeThing(ThingDefOf.Steel);

// Creation with stuff material
Thing sword = ThingMaker.MakeThing(ThingDefOf.MeleeWeapon_Gladius,
                                   ThingDefOf.Plasteel);

// Full process (what MakeThing does internally):
// 1. Instantiates the C# class specified by thingDef.thingClass
// 2. Assigns thing.def = thingDef
// 3. Assigns thing.Stuff = stuff (if applicable)
// 4. Sets hit points to max
// 5. Calls thing.PostMake()
//    - For ThingWithComps, this calls InitializeComps()
//      which instantiates all ThingComp instances from CompProperties
```

### GenSpawn

`GenSpawn` handles placing Things onto the map. The core method has several overloads:

```csharp
// Simple spawn at position
Thing spawned = GenSpawn.Spawn(myThing, position, map);

// Spawn with rotation
GenSpawn.Spawn(myThing, position, map, Rot4.South);

// Spawn from ThingDef directly
GenSpawn.Spawn(ThingDefOf.Steel, position, map);

// WipeMode options control what happens to existing things at the position:
// - WipeMode.Vanish: Silently remove existing things
// - WipeMode.FullRefund: Refund resources from existing things
// - WipeMode.VanishOrMoveAside: Move items aside if possible
GenSpawn.Spawn(myThing, position, map, Rot4.North, WipeMode.FullRefund);
```

### GenPlace

`GenPlace` provides higher-level placement that finds valid positions:

```csharp
// Try to place near a target cell, spreading outward if occupied
GenPlace.TryPlaceThing(thing, targetCell, map, ThingPlaceMode.Near);

// Direct placement (exact cell only)
GenPlace.TryPlaceThing(thing, targetCell, map, ThingPlaceMode.Direct);
```

### ThingStuffPair

A convenience struct pairing a ThingDef with a stuff material:

```csharp
public struct ThingStuffPair
{
    public ThingDef thing;
    public ThingDef stuff;
    public float commonalityMultiplier;
}

// Used in item generation for traders, rewards, raid equipment, etc.
ThingStuffPair pair = new ThingStuffPair(ThingDefOf.Apparel_FlakVest,
                                         ThingDefOf.Plasteel);
```

## Quality System

Quality determines the overall effectiveness and value of crafted items. The quality level affects stats like damage, armor, beauty, and market value.

### QualityCategory Enum

```csharp
public enum QualityCategory : byte
{
    Awful,          // 0 - Stat multiplier ~50%
    Poor,           // 1 - Stat multiplier ~75%
    Normal,         // 2 - Stat multiplier 100% (baseline)
    Good,           // 3 - Stat multiplier ~115%
    Excellent,      // 4 - Stat multiplier ~130%
    Masterwork,     // 5 - Stat multiplier ~165%
    Legendary       // 6 - Stat multiplier ~200%
}
```

### Quality Generation

Quality is assigned when an item is crafted. The algorithm uses a Gaussian distribution centered on the crafter's skill level:

```csharp
// Simplified version of QualityUtility.GenerateQualityCreatedByPawn
public static QualityCategory GenerateQualityCreatedByPawn(Pawn pawn, SkillDef skill)
{
    int relevantSkill = pawn.skills.GetSkill(skill).Level;
    float centerX;
    
    // Map skill level to quality center
    switch (relevantSkill)
    {
        case 0:  centerX = 0.0f; break;   // Awful
        case 1:  centerX = 0.2f; break;
        // ...skill levels 2-19 map progressively higher...
        case 10: centerX = 2.8f; break;   // Normal-Good
        case 15: centerX = 3.8f; break;   // Good-Excellent
        case 20: centerX = 5.0f; break;   // Masterwork
        default: centerX = 2.0f; break;
    }
    
    // Gaussian distribution with standard deviation 1.25
    float quality = Rand.Gaussian(centerX, 1.25f);
    quality = Mathf.Clamp(quality, 0, (int)QualityCategory.Masterwork);
    
    // Inspiration can bump quality by +2 grades (up to Legendary)
    if (pawn.InspirationDef == InspirationDefOf.Inspired_Creativity)
        quality += 2;
    
    return (QualityCategory)(int)quality;
}
```

### Adding Quality to Custom Items

```xml
<ThingDef ParentName="BaseWeapon">
  <defName>MyQualityWeapon</defName>
  <comps>
    <li Class="CompProperties_Quality"/>  <!-- This is all you need -->
  </comps>
</ThingDef>
```

Accessing quality in code:

```csharp
CompQuality compQuality = thing.TryGetComp<CompQuality>();
if (compQuality != null)
{
    QualityCategory quality = compQuality.Quality;
    // Quality affects stat multipliers automatically via StatWorker
}
```

## Stuff System (Materials)

The stuff system allows items and buildings to be constructed from different materials, each affecting the final product's stats.

### StuffProperties Fields

| Field | Type | Description |
|---|---|---|
| `categories` | `List<StuffCategoryDef>` | Which stuff categories this material belongs to (Metallic, Woody, Stony, Fabric, Leathery) |
| `appearance` | `StuffAppearanceDef` | Visual style (Smooth, Rough, Planks, Metal) |
| `color` | `Color` | Tint applied to items made from this stuff |
| `statOffsets` | `List<StatModifier>` | Flat stat additions |
| `statFactors` | `List<StatModifier>` | Multiplicative stat modifications |
| `smeltable` | `bool` | Whether items made from this can be smelted |
| `soundImpactStuff` | `SoundDef` | Sound when hit |
| `soundMeleeHitSharp` | `SoundDef` | Sound for sharp melee hits |
| `soundMeleeHitBlunt` | `SoundDef` | Sound for blunt melee hits |

### Vanilla StuffCategoryDef Values

| Category | Materials |
|---|---|
| `Metallic` | Steel, Plasteel, Gold, Silver, Uranium |
| `Woody` | Wood |
| `Stony` | Granite, Marble, Limestone, Slate, Sandstone |
| `Fabric` | Cloth, Synthread, Devilstrand, Hyperweave |
| `Leathery` | All leather types |

### Making an Item Stuffable

```xml
<ThingDef>
  <defName>MyStuffableWall</defName>
  <costStuffCount>5</costStuffCount>  <!-- Amount of stuff required -->
  <stuffCategories>
    <li>Metallic</li>
    <li>Woody</li>
    <li>Stony</li>
  </stuffCategories>
</ThingDef>
```

### Defining a Custom Stuff Material

```xml
<ThingDef ParentName="ResourceBase">
  <defName>Mythril</defName>
  <label>mythril</label>
  <description>A rare magical metal.</description>
  <graphicData>
    <texPath>Things/Item/Resource/Mythril</texPath>
    <graphicClass>Graphic_StackCount</graphicClass>
  </graphicData>
  <statBases>
    <MaxHitPoints>200</MaxHitPoints>
    <MarketValue>15</MarketValue>
    <Mass>0.4</Mass>
  </statBases>
  <thingCategories>
    <li>ResourcesRaw</li>
  </thingCategories>
  <stuffProps>
    <categories>
      <li>Metallic</li>
    </categories>
    <appearance>Metal</appearance>
    <color>(0.6, 0.8, 1.0)</color>
    <smeltable>true</smeltable>
    <statOffsets>
      <Beauty>3</Beauty>
    </statOffsets>
    <statFactors>
      <MaxHitPoints>2.0</MaxHitPoints>
      <MarketValue>5.0</MarketValue>
      <ArmorRating_Sharp>1.8</ArmorRating_Sharp>
      <ArmorRating_Blunt>1.2</ArmorRating_Blunt>
    </statFactors>
  </stuffProps>
</ThingDef>
```

## Thing Graphic Rendering Pipeline

RimWorld's rendering system converts `GraphicData` XML into displayable textures through a multi-stage pipeline.

### Graphic Classes

| Class | Texture Requirement | Usage |
|---|---|---|
| `Graphic_Single` | One texture: `texPath.png` | Items, single-facing buildings |
| `Graphic_Multi` | 2-4 textures: `texPath_north.png`, `_south.png`, `_east.png`, `_west.png` | Rotatable buildings, pawns |
| `Graphic_StackCount` | Multiple textures: `texPath_a.png`, `texPath_b.png`, `texPath_c.png` | Stackable resources (steel, wood) |
| `Graphic_Random` | Folder of textures: `texPath/NameA.png`, `texPath/NameB.png` | Plants, natural objects |
| `Graphic_Appearances` | Folder with appearance subsets | Stuff-dependent appearance (walls) |
| `Graphic_Linked` | Texture atlas for adjacency | Connected structures (walls, fences) |
| `Graphic_Cluster` | Multiple cluster textures | Rock chunks, natural clusters |
| `Graphic_Flicker` | Two alternating textures | Torches, campfires |

### Shader Types

| ShaderType | Effect |
|---|---|
| `ShaderTypeDefOf.Cutout` | Standard with alpha cutout (no transparency) |
| `ShaderTypeDefOf.CutoutComplex` | Supports two-color masking (stuff color + secondary) |
| `ShaderTypeDefOf.Transparent` | Full alpha transparency |
| `ShaderTypeDefOf.TransparentPostLight` | Transparent, rendered after lighting |
| `ShaderTypeDefOf.MetaOverlay` | Overlay rendering for designations |
| `ShaderTypeDefOf.MoteGlow` | Glowing mote particles |

### Rendering Pipeline Flow

```
ThingDef.graphicData (XML)
  |
  v
GraphicData.Init()
  |--- Determines GraphicClass type
  |--- Loads textures from texPath via ContentFinder<Texture2D>
  |--- Applies shader and material properties
  |--- Caches result in GraphicDatabase
  |
  v
Graphic instance (cached, shared across same-def Things)
  |
  v
Thing.Draw() / Thing.Print()
  |--- For MapMeshOnly: baked into SectionLayer mesh (efficient, static)
  |--- For RealtimeOnly: drawn each frame via DrawMesh (dynamic)
  |--- Applies rotation, stuff color, damage overlay
  |
  v
CompProperties can modify rendering:
  |--- CompGlower adds light
  |--- CompFireOverlay adds fire effect
  |--- CompPowerPlant adds wind animation
```

### GraphicData Complete Field Reference

| Field | Type | Default | Description |
|---|---|---|---|
| `texPath` | `string` | -- | Path relative to Textures/ folder (no extension) |
| `graphicClass` | `Type` | -- | Which Graphic subclass to use |
| `shaderType` | `ShaderTypeDef` | -- | Rendering shader |
| `shaderParameters` | `List<ShaderParameter>` | -- | Custom shader uniforms |
| `color` | `Color` | white | Primary tint color |
| `colorTwo` | `Color` | white | Secondary color (for CutoutComplex) |
| `drawSize` | `Vector2` | (1,1) | Scale of the rendered graphic |
| `onGroundRandomRotateAngle` | `float` | 0 | Random rotation when on ground |
| `drawRotated` | `bool` | true | Whether rotation affects rendering |
| `allowFlip` | `bool` | true | Allow east-west flip optimization |
| `flipExtraRotation` | `float` | 0 | Extra rotation when flipped |
| `shadowData` | `ShadowData` | -- | Drop shadow configuration |
| `damageData` | `DamageGraphicData` | -- | Damage overlay settings |
| `linkType` | `LinkDrawerType` | None | How to connect with adjacent things |
| `linkFlags` | `LinkFlags` | -- | Which categories to link with |

### Texture File Requirements

- Format: PNG recommended (JPG, PSD, DDS also supported)
- Location: `Textures/` folder in your mod directory
- Naming: Must match `texPath` exactly (case-sensitive on some platforms)
- Power-of-two dimensions are not required but recommended for performance
- Transparency: Use alpha channel in PNG for cutout/transparent shaders
