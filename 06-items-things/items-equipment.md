# Items and Equipment

This document covers weapons, apparel, equipment, and inventory systems in RimWorld -- everything a pawn can carry, wear, or wield.

## Weapons Overview

Weapons in RimWorld are Things with `category` set to `Item` and combat-related properties. They fall into two categories: ranged weapons (guns, bows) and melee weapons (swords, clubs).

### Abstract Base Definitions

Vanilla defines a hierarchy of abstract ThingDefs that weapons inherit from. Understanding these is critical for modding:

```
BaseWeapon (Abstract)                  -- Core weapon properties
  |--- BaseGun (Abstract)             -- Ranged weapon defaults
  |       |--- BaseMakeableGun        -- Craftable ranged weapons
  |       |--- BaseBullet             -- Projectile base
  |
  |--- BaseMeleeWeapon (Abstract)     -- Melee weapon defaults
          |--- BaseMeleeWeapon_Sharp  -- Bladed weapons
          |--- BaseMeleeWeapon_Blunt  -- Blunt weapons
```

### Ranged Weapon ThingDef

A complete ranged weapon requires two ThingDefs: the projectile (bullet) and the gun itself.

```xml
<!-- ===== Projectile Definition ===== -->
<ThingDef ParentName="BaseBullet">
  <defName>Bullet_CustomRifle</defName>
  <label>custom rifle bullet</label>
  <graphicData>
    <texPath>Things/Projectile/Bullet_Small</texPath>
    <graphicClass>Graphic_Single</graphicClass>
  </graphicData>
  <projectile>
    <damageDef>Bullet</damageDef>
    <damageAmountBase>12</damageAmountBase>
    <stoppingPower>1.5</stoppingPower>
    <speed>70</speed>
    <armorPenetrationBase>0.22</armorPenetrationBase>
  </projectile>
</ThingDef>

<!-- ===== Gun Definition ===== -->
<ThingDef ParentName="BaseMakeableGun">
  <defName>Gun_CustomRifle</defName>
  <label>custom rifle</label>
  <description>A precision rifle for medium-range engagements.</description>
  <graphicData>
    <texPath>Things/Item/Equipment/WeaponRanged/CustomRifle</texPath>
    <graphicClass>Graphic_Single</graphicClass>
  </graphicData>
  <soundInteract>Interact_Rifle</soundInteract>
  <weaponClasses>
    <li>RangedLight</li>
  </weaponClasses>
  <statBases>
    <WorkToMake>32000</WorkToMake>
    <Mass>3.5</Mass>
    <AccuracyTouch>0.55</AccuracyTouch>
    <AccuracyShort>0.70</AccuracyShort>
    <AccuracyMedium>0.80</AccuracyMedium>
    <AccuracyLong>0.65</AccuracyLong>
    <RangedWeapon_Cooldown>1.8</RangedWeapon_Cooldown>
  </statBases>
  <recipeMaker>
    <researchPrerequisite>GunsmithingBasic</researchPrerequisite>
    <skillRequirements>
      <Crafting>6</Crafting>
    </skillRequirements>
    <recipeUsers>
      <li>TableMachining</li>
    </recipeUsers>
  </recipeMaker>
  <costList>
    <Steel>60</Steel>
    <ComponentIndustrial>4</ComponentIndustrial>
  </costList>
  <weaponTags>
    <li>IndustrialGunAdvanced</li>
  </weaponTags>
  <verbs>
    <li>
      <verbClass>Verb_Shoot</verbClass>
      <hasStandardCommand>true</hasStandardCommand>
      <defaultProjectile>Bullet_CustomRifle</defaultProjectile>
      <warmupTime>1.5</warmupTime>
      <range>30.9</range>
      <burstShotCount>1</burstShotCount>
      <soundCast>Shot_BoltActionRifle</soundCast>
      <soundCastTail>GunTail_Medium</soundCastTail>
      <muzzleFlashScale>9</muzzleFlashScale>
    </li>
  </verbs>
  <tools>
    <li>
      <label>stock</label>
      <capacities>
        <li>Blunt</li>
      </capacities>
      <power>9</power>
      <cooldownTime>2.0</cooldownTime>
    </li>
    <li>
      <label>barrel</label>
      <capacities>
        <li>Blunt</li>
        <li>Poke</li>
      </capacities>
      <power>9</power>
      <cooldownTime>2.0</cooldownTime>
    </li>
  </tools>
</ThingDef>
```

### Melee Weapon ThingDef

Melee weapons do not use `<verbs>` for their primary attacks. Instead, they rely entirely on `<tools>` definitions.

```xml
<ThingDef ParentName="BaseMeleeWeapon_Sharp">
  <defName>MeleeWeapon_CustomSword</defName>
  <label>custom sword</label>
  <description>A finely crafted blade.</description>
  <graphicData>
    <texPath>Things/Item/Equipment/WeaponMelee/CustomSword</texPath>
    <graphicClass>Graphic_Single</graphicClass>
  </graphicData>
  <techLevel>Medieval</techLevel>
  <statBases>
    <WorkToMake>14000</WorkToMake>
    <Mass>1.8</Mass>
  </statBases>
  <stuffCategories>
    <li>Metallic</li>
  </stuffCategories>
  <costStuffCount>50</costStuffCount>
  <recipeMaker>
    <recipeUsers>
      <li>ElectricSmithy</li>
      <li>FueledSmithy</li>
    </recipeUsers>
    <skillRequirements>
      <Crafting>4</Crafting>
    </skillRequirements>
  </recipeMaker>
  <weaponTags>
    <li>MedievalMeleeAdvanced</li>
  </weaponTags>
  <equippedAngleOffset>-65</equippedAngleOffset>
  <tools>
    <li>
      <label>edge</label>
      <capacities>
        <li>Cut</li>
      </capacities>
      <power>20</power>
      <armorPenetration>0.30</armorPenetration>
      <cooldownTime>2.0</cooldownTime>
    </li>
    <li>
      <label>point</label>
      <capacities>
        <li>Stab</li>
      </capacities>
      <power>20</power>
      <armorPenetration>0.35</armorPenetration>
      <cooldownTime>2.0</cooldownTime>
    </li>
    <li>
      <label>pommel</label>
      <capacities>
        <li>Blunt</li>
      </capacities>
      <power>9</power>
      <cooldownTime>2.0</cooldownTime>
    </li>
  </tools>
</ThingDef>
```

## Verb System

Verbs define how weapons (and pawns) perform attacks. Every ranged weapon has at least one verb; melee attacks use the Tool system instead.

### VerbProperties Fields

| Field | Type | Default | Description |
|---|---|---|---|
| `verbClass` | `Type` | `Verb` | The C# behavior class |
| `isPrimary` | `bool` | `true` | Whether this is the main attack |
| `hasStandardCommand` | `bool` | `false` | Show fire button in UI |
| `defaultProjectile` | `ThingDef` | -- | Projectile to fire |
| `warmupTime` | `float` | 0 | Seconds before firing |
| `range` | `float` | 1.42 | Maximum range in cells |
| `minRange` | `float` | 0 | Minimum firing range |
| `burstShotCount` | `int` | 1 | Shots per burst |
| `ticksBetweenBurstShots` | `int` | 15 | Ticks between burst shots |
| `soundCast` | `SoundDef` | -- | Firing sound effect |
| `soundCastTail` | `SoundDef` | -- | Tail sound after firing |
| `muzzleFlashScale` | `float` | 0 | Size of muzzle flash |
| `noiseRadius` | `float` | 3 | Alert radius when fired |
| `forcedMissRadius` | `float` | 0 | Forced miss area (for grenades) |
| `requireLineOfSight` | `bool` | `true` | Needs clear line of sight |
| `onlyManualCast` | `bool` | `false` | Requires manual activation |
| `stopBurstWithoutLos` | `bool` | `true` | Stop burst if LOS lost |
| `consumeFuelPerShot` | `float` | 0 | Fuel consumed per shot (turrets) |
| `targetable` | `bool` | `true` | Can be aimed at targets |
| `accuracyTouch` | `float` | 1.0 | Accuracy at touch range |
| `accuracyShort` | `float` | 1.0 | Accuracy at short range |
| `accuracyMedium` | `float` | 1.0 | Accuracy at medium range |
| `accuracyLong` | `float` | 1.0 | Accuracy at long range |
| `ai_IsBuildingDestroyer` | `bool` | `false` | AI prefers vs buildings |
| `ai_IsWeapon` | `bool` | `true` | AI treats as weapon |

### Verb Classes

| Class | Usage |
|---|---|
| `Verb_Shoot` | Standard repeatable ranged attack |
| `Verb_ShootOneUse` | Single-use weapon (rocket launcher), destroys weapon after use |
| `Verb_LaunchProjectile` | Base class for projectile-launching verbs |
| `Verb_MeleeAttack` | Standard melee strike |
| `Verb_MeleeApplyHediff` | Melee attack that applies a health condition |
| `Verb_Spawn` | Spawns a thing when used; single-use on equipment, repeatable on hediffs |
| `Verb_CastAbility` | Used by the ability/psycast system |

### Tool System (Melee)

Tools define individual melee attack options. Each tool has one or more `ManeuverDef` capacities that determine what type of damage it deals.

```xml
<tools>
  <li>
    <label>blade</label>                 <!-- Displayed in combat log -->
    <capacities>
      <li>Cut</li>                       <!-- ManeuverDef: determines DamageDef -->
      <li>Stab</li>
    </capacities>
    <power>18</power>                    <!-- Base damage -->
    <armorPenetration>0.25</armorPenetration>  <!-- 0.0 to 1.0 -->
    <cooldownTime>2.0</cooldownTime>     <!-- Seconds between attacks -->
    <linkedBodyPartsGroup>LeftHand</linkedBodyPartsGroup>  <!-- For natural attacks -->
    <chanceFactor>1.0</chanceFactor>     <!-- Relative selection weight -->
  </li>
</tools>
```

### Built-in ManeuverDef Capacities

| Capacity | DamageDef | Description |
|---|---|---|
| `Cut` | `Cut` | Slashing attacks (swords, axes) |
| `Stab` | `Stab` | Piercing attacks (spears, knives) |
| `Blunt` | `Blunt` | Impact attacks (maces, clubs, fists) |
| `Poke` | `Blunt` | Light impact (barrels, handles) |
| `Scratch` | `Scratch` | Animal claws |
| `Bite` | `Bite` | Animal bites |
| `ToxicBite` | `ToxicBite` | Venomous bites |

## Apparel System

Apparel items are wearable Things that provide protection, stat bonuses, and visual changes to pawns.

### ApparelProperties Fields

| Field | Type | Description |
|---|---|---|
| `bodyPartGroups` | `List<BodyPartGroupDef>` | Which body parts this covers |
| `layers` | `List<ApparelLayerDef>` | Which apparel layers it occupies |
| `wornGraphicPath` | `string` | Texture path for the worn appearance |
| `tags` | `List<string>` | Outfit generation tags (e.g., "IndustrialBasic") |
| `defaultOutfitTags` | `List<string>` | Tags for default outfit inclusion |
| `wearPerDay` | `float` | Durability loss per day worn |
| `careIfWornByCorpse` | `bool` | Mood penalty if taken from a corpse |
| `hatRenderedFrontOfFace` | `bool` | Hat draws in front of face |
| `useDeflectMetalEffect` | `bool` | Metal spark effect on deflection |

### Apparel Layers

Layers determine stacking rules. Only one piece of apparel per layer per body part group is allowed.

| Layer | Priority | Description | Examples |
|---|---|---|---|
| `Skin` | 1 | Closest to body | Tribalwear, jumpsuit |
| `Middle` | 2 | Over skin layer | Button-down shirt, pants |
| `Shell` | 3 | Outer layer | Jacket, duster, flak vest |
| `Belt` | 4 | Utility belt slot | Utility belt items |
| `Overhead` | 5 | Head covering | Helmets, hats |
| `EyeCover` | 6 | Eye slot | Blindfold |

### BodyPartGroupDef

Body part groups define which areas of the body apparel covers:

| Group | Body Parts Covered |
|---|---|
| `Torso` | Chest, abdomen |
| `UpperHead` | Top of head |
| `FullHead` | Entire head (eyes, nose, jaw, ears) |
| `Eyes` | Eyes only |
| `Teeth` | Jaw/teeth |
| `Neck` | Neck |
| `Shoulders` | Shoulders |
| `Arms` | Arms |
| `Hands` | Hands |
| `Legs` | Legs |
| `Feet` | Feet |

### Creating Custom Apparel

```xml
<ThingDef ParentName="ApparelMakeableBase">
  <defName>Apparel_TacticalVest</defName>
  <label>tactical vest</label>
  <description>A reinforced tactical vest providing moderate protection.</description>
  <techLevel>Industrial</techLevel>
  <graphicData>
    <texPath>Things/Pawn/Humanlike/Apparel/TacticalVest/TacticalVest</texPath>
    <graphicClass>Graphic_Single</graphicClass>
  </graphicData>
  <costStuffCount>80</costStuffCount>
  <stuffCategories>
    <li>Fabric</li>
    <li>Leathery</li>
  </stuffCategories>
  <costList>
    <ComponentIndustrial>2</ComponentIndustrial>
  </costList>
  <statBases>
    <WorkToMake>12000</WorkToMake>
    <MaxHitPoints>200</MaxHitPoints>
    <Mass>3.0</Mass>
    <StuffEffectMultiplierArmor>0.45</StuffEffectMultiplierArmor>
    <StuffEffectMultiplierInsulation_Cold>0.20</StuffEffectMultiplierInsulation_Cold>
    <StuffEffectMultiplierInsulation_Heat>0.15</StuffEffectMultiplierInsulation_Heat>
    <EquipDelay>3</EquipDelay>
  </statBases>
  <equippedStatOffsets>
    <MoveSpeed>-0.10</MoveSpeed>
  </equippedStatOffsets>
  <thingCategories>
    <li>ApparelArmor</li>
  </thingCategories>
  <apparel>
    <bodyPartGroups>
      <li>Torso</li>
      <li>Neck</li>
      <li>Shoulders</li>
    </bodyPartGroups>
    <layers>
      <li>Shell</li>
    </layers>
    <wornGraphicPath>Things/Pawn/Humanlike/Apparel/TacticalVest/TacticalVest</wornGraphicPath>
    <tags>
      <li>IndustrialMilitaryAdvanced</li>
    </tags>
    <useDeflectMetalEffect>true</useDeflectMetalEffect>
  </apparel>
  <recipeMaker>
    <recipeUsers>
      <li>ElectricTailoringBench</li>
    </recipeUsers>
    <skillRequirements>
      <Crafting>6</Crafting>
    </skillRequirements>
    <researchPrerequisite>FlakArmor</researchPrerequisite>
  </recipeMaker>
  <comps>
    <li Class="CompProperties_Quality"/>
  </comps>
  <colorGenerator Class="ColorGenerator_StandardApparel"/>
</ThingDef>
```

### Apparel Conflict Rules

Two pieces of apparel conflict if they share both a `bodyPartGroup` AND a `layer`. For example:

- A flak vest (Shell + Torso) conflicts with a duster (Shell + Torso).
- A flak vest (Shell + Torso) does NOT conflict with a flak helmet (Overhead + FullHead).
- A shirt (Middle + Torso) does NOT conflict with a flak vest (Shell + Torso).

```csharp
// ApparelUtility checks for conflicts
public static bool CanWearTogether(ThingDef a, ThingDef b, BodyDef body)
{
    // Returns false if any body part group + layer combination overlaps
    foreach (var groupA in a.apparel.GetInterferingBodyPartGroups(body))
    {
        foreach (var groupB in b.apparel.GetInterferingBodyPartGroups(body))
        {
            if (groupA == groupB && SharesLayer(a, b))
                return false;
        }
    }
    return true;
}
```

## Equipment System

### CompEquippable

Equipment (weapons) are managed through `CompEquippable`, which is automatically added to Things with verbs. It provides the link between the weapon Thing and the pawn wielding it.

```csharp
public class CompEquippable : ThingComp
{
    // The verb instances for this weapon
    public VerbTracker verbTracker;
    
    // Primary attack verb
    public Verb PrimaryVerb => verbTracker.PrimaryVerb;
    
    // All available verbs
    public List<Verb> AllVerbs => verbTracker.AllVerbs;
}
```

### Equipment Slots

Pawns have a single primary equipment slot managed by `Pawn_EquipmentTracker`:

```csharp
public class Pawn_EquipmentTracker : IExposable
{
    // The currently equipped primary weapon
    public ThingWithComps Primary { get; }
    
    // All equipment (currently just primary slot)
    public List<ThingWithComps> AllEquipmentListForReading { get; }
    
    // Equip/unequip operations
    public void AddEquipment(ThingWithComps newEq);
    public void MakeRoomFor(ThingWithComps newEq);
    public bool TryDropEquipment(ThingWithComps eq, out ThingWithComps dropped,
                                  IntVec3 pos, bool forbid = true);
}
```

### equippedStatOffsets

Weapons and apparel can modify pawn stats while equipped:

```xml
<equippedStatOffsets>
  <MoveSpeed>-0.15</MoveSpeed>       <!-- Reduces movement speed -->
  <ShootingAccuracyPawn>2</ShootingAccuracyPawn>  <!-- Bonus to shooting -->
  <MeleeHitChance>0.05</MeleeHitChance>
  <PsychicSensitivity>0.10</PsychicSensitivity>
  <SocialImpact>0.20</SocialImpact>
</equippedStatOffsets>
```

## Inventory System

### Pawn_InventoryTracker

Every pawn has an inventory for carrying items that are not equipped or worn:

```csharp
public class Pawn_InventoryTracker : IExposable, IThingHolder
{
    // The container holding inventory items
    public ThingOwner<Thing> innerContainer;
    
    // Check capacity
    public bool CanFitInInventory(Thing item, out int count);
    
    // Item operations
    public void TryAddItemNotForSale(Thing item);
    public void TryMoveItemToContainer(Thing item, ThingOwner container);
    public Thing GetDirectlyHeldThingByDef(ThingDef thingDef);
    public bool Contains(ThingDef thingDef);
}
```

### ThingOwner

`ThingOwner<T>` is the generic container class used throughout RimWorld for holding Things. It handles stack merging, capacity limits, and notifications.

```csharp
public class ThingOwner<T> : ThingOwner where T : Thing
{
    // Core operations
    public bool TryAdd(Thing item, int count);
    public bool TryAdd(Thing item);
    public Thing Take(Thing thing, int count);
    public bool Remove(Thing item);
    public bool Contains(Thing item);
    
    // The underlying list
    public List<T> InnerListForReading { get; }
    
    // Capacity management
    public int Count { get; }
    public int TotalStackCount { get; }
}
```

### ThingOwner Usage Across the Game

| Location | Usage |
|---|---|
| `Pawn_InventoryTracker.innerContainer` | Pawn carried items |
| `Pawn_ApparelTracker.WornApparel` | Worn clothing/armor |
| `Building_Storage` | Stockpile zone contents |
| `CompTransporter.innerContainer` | Drop pod cargo |
| `Caravan.AllThings` | Items carried by caravans |
| `MinifiedThing.innerContainer` | The building inside a minified package |

## Quality Generation and Effects

### How Quality Affects Stats

Quality modifies weapon/apparel stats through stat multipliers defined in the quality's `StatFactor`:

| Quality | Sharp Armor | Blunt Armor | Market Value | Beauty |
|---|---|---|---|---|
| Awful | 0.50 | 0.50 | 0.50 | 0.10 |
| Poor | 0.75 | 0.75 | 0.75 | 0.50 |
| Normal | 1.00 | 1.00 | 1.00 | 1.00 |
| Good | 1.15 | 1.15 | 1.25 | 2.00 |
| Excellent | 1.30 | 1.30 | 1.55 | 3.00 |
| Masterwork | 1.45 | 1.45 | 2.50 | 5.00 |
| Legendary | 1.65 | 1.65 | 5.00 | 8.00 |

### Weapon-Specific Quality Modifiers

For weapons, quality affects damage, accuracy, and cooldown through the relevant `StatDef` quality factors. A Legendary weapon deals significantly more damage and is more accurate than an Awful one.

### Forcing Quality in Code

```csharp
// Generate an item with a specific quality
Thing weapon = ThingMaker.MakeThing(ThingDefOf.Gun_BoltActionRifle);
CompQuality comp = weapon.TryGetComp<CompQuality>();
if (comp != null)
{
    comp.SetQuality(QualityCategory.Masterwork, ArtGenerationContext.Colony);
}
GenSpawn.Spawn(weapon, position, map);
```

## RecipeMaker -- Shorthand for Crafting

The `recipeMaker` block in a ThingDef is a convenient shorthand that auto-generates a `RecipeDef` for crafting the item. This avoids having to write a separate RecipeDef XML.

```xml
<recipeMaker>
  <recipeUsers>                       <!-- Workbenches that can craft this -->
    <li>TableMachining</li>
    <li>ElectricSmithy</li>
  </recipeUsers>
  <researchPrerequisite>Gunsmithing</researchPrerequisite>
  <skillRequirements>
    <Crafting>6</Crafting>
  </skillRequirements>
  <workSpeedStat>GeneralLaborSpeed</workSpeedStat>
  <workSkill>Crafting</workSkill>
  <effectWorking>Smith</effectWorking>
  <soundWorking>Recipe_Machining</soundWorking>
  <unfinishedThingDef>UnfinishedGun</unfinishedThingDef>
  <displayPriority>400</displayPriority>
</recipeMaker>
```

When this block is present, RimWorld auto-generates a RecipeDef at load time using the ThingDef's `costList`, `costStuffCount`, `stuffCategories`, and `statBases.WorkToMake` to fill in the recipe's ingredients, stuff requirements, and work amount.

## Creating Custom Weapons -- Step by Step

1. **Choose a parent**: `BaseMakeableGun` for craftable ranged, `BaseMeleeWeapon_Sharp` or `BaseMeleeWeapon_Blunt` for melee.
2. **Define the projectile** (ranged only): Create a ThingDef with `ParentName="BaseBullet"` specifying damage, speed, and armor penetration.
3. **Define the weapon ThingDef**: Set graphicData, statBases, verbs (ranged) or tools (melee), and weaponTags.
4. **Add crafting**: Use `recipeMaker` or a standalone `RecipeDef`.
5. **Add textures**: Place PNG files in `Textures/Things/Item/Equipment/...`.
6. **Test**: Use dev mode "Spawn Thing" to test in-game.

## Creating Custom Apparel -- Step by Step

1. **Choose a parent**: `ApparelMakeableBase` for craftable apparel.
2. **Define coverage**: Set `bodyPartGroups` and `layers` to determine what it covers and which slot it occupies.
3. **Set armor stats**: Use `StuffEffectMultiplierArmor` for stuff-dependent armor, or direct `ArmorRating_Sharp`/`ArmorRating_Blunt` stats.
4. **Add worn graphics**: Create textures at `wornGraphicPath` with the appropriate naming (for multi-direction: `_north`, `_south`, `_east`).
5. **Set trade/outfit tags**: Add `thingCategories` and `apparel.tags` for proper categorization.
6. **Add crafting**: Use `recipeMaker` with the appropriate tailoring bench or smithy.
