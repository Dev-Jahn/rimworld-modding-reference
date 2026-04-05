# Combat System

RimWorld's combat system encompasses damage types, weapons, verbs, projectiles, armor, body parts, and the hediff (health difference) system. Understanding these interconnected systems is essential for creating weapons, abilities, injuries, and combat-related events.

## Damage Pipeline Overview

```
Attack initiated
  → Verb.TryCastShot()
      → Create Projectile (ranged) or apply melee hit
          → DamageInfo created (amount, def, body part, AP, etc.)
              → Thing.TakeDamage(dinfo)
                  → DamageWorker.Apply(dinfo, thing)
                      → If pawn: ApplyToPawn()
                          → ArmorUtility.GetPostArmorDamage()
                              → Check each apparel layer (outer → inner)
                              → Random roll vs effective armor
                              → Deflect / diminish / penetrate
                          → ChooseHitPart() → select body part
                          → Apply HediffDef injury to body part
                          → Check for part destruction / death
```

## DamageDef

A `DamageDef` defines a type of damage in the game.

### XML Structure

```xml
<DamageDef>
  <defName>MyCustomDamage</defName>
  <label>custom damage</label>
  <workerClass>MyMod.DamageWorker_Custom</workerClass>

  <!-- Damage category -->
  <armorCategory>Sharp</armorCategory>

  <!-- Whether this damage type is external -->
  <externalViolence>true</externalViolence>

  <!-- What hediff to apply -->
  <hediff>Cut</hediff>
  <hediffSkin>Cut</hediffSkin>
  <hediffSolid>Crack</hediffSolid>

  <!-- Flags -->
  <hasForcefulImpact>true</hasForcefulImpact>
  <harmsHealth>true</harmsHealth>
  <makesBlood>true</makesBlood>
  <canInterruptJobs>true</canInterruptJobs>
  <isExplosive>false</isExplosive>
  <makesAnimalsFlee>true</makesAnimalsFlee>
  <buildingDamageFactor>1.0</buildingDamageFactor>
  <plantDamageFactor>1.0</plantDamageFactor>

  <!-- Visual/audio -->
  <impactSoundType>Slice</impactSoundType>
  <deathMessage>{0} has been sliced to death.</deathMessage>
</DamageDef>
```

### Key DamageDef Fields

| Field | Type | Description |
|-------|------|-------------|
| `workerClass` | Type | DamageWorker subclass handling application |
| `armorCategory` | DamageArmorCategoryDef | Which armor stat resists this (Sharp, Blunt, Heat) |
| `hediff` | HediffDef | Default injury hediff applied |
| `hediffSkin` | HediffDef | Injury applied to fleshy body parts |
| `hediffSolid` | HediffDef | Injury applied to solid body parts (bone) |
| `externalViolence` | bool | Whether this counts as external violence for death tracking |
| `hasForcefulImpact` | bool | Whether it staggers the target |
| `isExplosive` | bool | Whether this comes from an explosion |
| `makesBlood` | bool | Whether to spawn blood filth |
| `buildingDamageFactor` | float | Damage multiplier against buildings |
| `plantDamageFactor` | float | Damage multiplier against plants |

### Vanilla Damage Types

| DamageDef | Armor Category | Hediff (Skin) | Hediff (Solid) |
|-----------|----------------|---------------|----------------|
| `Cut` | Sharp | Cut | Crack |
| `Stab` | Sharp | Stab | Crack |
| `Scratch` | Sharp | Scratch | Crack |
| `Bite` | Sharp | Bite | Crack |
| `Bullet` | Sharp | Gunshot | Crack |
| `Arrow` | Sharp | Cut | Crack |
| `Blunt` | Blunt | Bruise | Crack |
| `Crush` | Blunt | Crush | Crack |
| `Poke` | Blunt | Bruise | Crack |
| `Flame` | Heat | Burn | Burn |
| `Frostbite` | -- | Frostbite | Frostbite |
| `Bomb` | Sharp | Shredded | Crack |
| `EMP` | -- | (no injury) | -- |
| `Deterioration` | -- | (thing damage) | -- |

## DamageWorker

The `DamageWorker` class processes damage application. The base class handles things (buildings, items); `DamageWorker_AddInjury` specializes for pawns.

```csharp
public class DamageWorker_Custom : DamageWorker_AddInjury
{
    public override DamageResult Apply(DamageInfo dinfo, Thing thing)
    {
        // Custom pre-processing
        Pawn pawn = thing as Pawn;
        if (pawn != null)
        {
            // Modify damage before applying
            float modifiedDamage = dinfo.Amount * GetCustomMultiplier(pawn);
            dinfo.SetAmount(modifiedDamage);
        }

        // Call base to handle standard armor + injury logic
        DamageResult result = base.Apply(dinfo, thing);

        // Custom post-processing
        if (pawn != null && result.totalDamageDealt > 0)
        {
            // Apply a custom hediff or effect
            ApplyCustomEffect(pawn, result);
        }

        return result;
    }
}
```

### DamageWorker_AddInjury Flow

1. `Apply(dinfo, thing)` -- entry point
2. If thing is Pawn, calls `ApplyToPawn(dinfo, pawn)`
3. `ArmorUtility.GetPostArmorDamage()` -- checks armor layers
4. `GetExactPartFromDamageInfo()` -- determines which body part is hit
5. Applies `HediffDef` injury to the specific `BodyPartRecord`
6. Checks if part health reaches zero (part destroyed)
7. Returns `DamageResult` with details about what happened

## Verb System

Verbs represent attack capabilities. Every weapon, pawn body part, and ability uses verbs.

### Verb Class Hierarchy

```
Verb (abstract base)
  ├─ Verb_Shoot          -- standard ranged weapon firing
  ├─ Verb_ShootOneUse    -- single-use ranged (e.g., rocket launcher)
  ├─ Verb_LaunchProjectile -- base for projectile verbs
  ├─ Verb_MeleeAttack    -- base for melee attacks
  │   ├─ Verb_MeleeAttackDamage -- damage-dealing melee
  │   └─ Verb_MeleeApplyHediff  -- hediff-applying melee (e.g., venom)
  ├─ Verb_CastAbility    -- psycasts and abilities
  ├─ Verb_BeatFire       -- firefighting
  └─ Verb_Bombardment    -- orbital bombardment
```

### VerbProperties

Verbs are configured through `VerbProperties` in weapon/thing XML:

```xml
<ThingDef ParentName="BaseGun">
  <defName>MyCustomGun</defName>
  <verbs>
    <li>
      <!-- Core verb settings -->
      <verbClass>Verb_Shoot</verbClass>
      <label>fire custom gun</label>
      <isPrimary>true</isPrimary>

      <!-- Range -->
      <range>30</range>
      <minRange>2</minRange>
      <requireLineOfSight>true</requireLineOfSight>

      <!-- Burst settings -->
      <burstShotCount>3</burstShotCount>
      <ticksBetweenBurstShots>8</ticksBetweenBurstShots>

      <!-- Timing -->
      <warmupTime>1.5</warmupTime>
      <defaultCooldownTime>2.0</defaultCooldownTime>

      <!-- Projectile -->
      <defaultProjectile>Bullet_MyCustom</defaultProjectile>

      <!-- Accuracy at different ranges -->
      <accuracyTouch>0.85</accuracyTouch>
      <accuracyShort>0.75</accuracyShort>
      <accuracyMedium>0.55</accuracyMedium>
      <accuracyLong>0.35</accuracyLong>

      <!-- Sound and visual -->
      <soundCast>Shot_Autopistol</soundCast>
      <muzzleFlashScale>8</muzzleFlashScale>
      <noiseRadius>3</noiseRadius>

      <!-- AI behavior -->
      <ai_IsWeapon>true</ai_IsWeapon>
      <ai_IsBuildingDestroyer>false</ai_IsBuildingDestroyer>
      <ai_AvoidFriendlyFireRadius>3</ai_AvoidFriendlyFireRadius>

      <!-- Melee-specific (for melee verbs) -->
      <meleeDamageDef>Cut</meleeDamageDef>
      <meleeDamageBaseAmount>12</meleeDamageBaseAmount>
      <meleeArmorPenetrationBase>0.25</meleeArmorPenetrationBase>
      <linkedBodyPartsGroup>LeftHand</linkedBodyPartsGroup>
    </li>
  </verbs>
</ThingDef>
```

### Key VerbProperties Fields

| Field | Type | Description |
|-------|------|-------------|
| `verbClass` | Type | Verb implementation class |
| `range` | float | Maximum attack distance (default 1.42 for melee) |
| `minRange` | float | Minimum attack distance |
| `burstShotCount` | int | Shots per burst (default 1) |
| `ticksBetweenBurstShots` | int | Delay between burst shots |
| `warmupTime` | float | Seconds to aim/prepare before attack |
| `defaultCooldownTime` | float | Seconds between attacks |
| `defaultProjectile` | ThingDef | Projectile to fire (ranged) |
| `accuracyTouch/Short/Medium/Long` | float | Hit chance at distance bands |
| `forcedMissRadius` | float | Forced miss area for high-caliber weapons |
| `meleeDamageDef` | DamageDef | Damage type for melee |
| `meleeDamageBaseAmount` | int | Base melee damage |
| `meleeArmorPenetrationBase` | float | Armor penetration for melee |
| `linkedBodyPartsGroup` | BodyPartGroupDef | Body part required for this verb |
| `onlyManualCast` | bool | AI cannot use this verb |
| `consumeFuelPerShot` | float | Fuel consumed per shot |
| `stopBurstWithoutLos` | bool | Stop burst if line of sight lost |

### Custom Verb Implementation

```csharp
public class Verb_MyCustomAttack : Verb_Shoot
{
    protected override bool TryCastShot()
    {
        // Custom pre-shot logic
        if (!base.TryCastShot())
            return false;

        // Custom post-shot effects
        if (currentTarget.Thing is Pawn targetPawn)
        {
            // Apply a hediff to the target
            targetPawn.health.AddHediff(
                MyHediffDefOf.Irradiated,
                null, // random body part
                new DamageInfo(DamageDefOf.Burn, 0f));
        }

        return true;
    }
}
```

## Projectile System

Projectiles are `ThingDef`s with `Projectile` properties.

```xml
<ThingDef ParentName="BaseBullet">
  <defName>Bullet_MyCustom</defName>
  <label>custom bullet</label>
  <graphicData>
    <texPath>Things/Projectile/Bullet_Small</texPath>
    <graphicClass>Graphic_Single</graphicClass>
  </graphicData>
  <projectile>
    <damageDef>Bullet</damageDef>
    <damageAmountBase>12</damageAmountBase>
    <armorPenetrationBase>0.20</armorPenetrationBase>
    <stoppingPower>1.0</stoppingPower>
    <speed>55</speed>
  </projectile>
</ThingDef>
```

### Key Projectile Properties

| Field | Type | Description |
|-------|------|-------------|
| `damageDef` | DamageDef | Type of damage dealt |
| `damageAmountBase` | int | Base damage amount |
| `armorPenetrationBase` | float | Base armor penetration value |
| `stoppingPower` | float | How much it staggers targets |
| `speed` | float | Projectile travel speed (cells/second) |
| `explosionRadius` | float | If >0, creates explosion on impact |
| `explosionDamageFalloff` | bool | Whether explosion damage falls off with distance |
| `preExplosionSpawnThingDef` | ThingDef | Thing spawned before explosion |
| `postExplosionSpawnThingDef` | ThingDef | Thing spawned after explosion (e.g., fire) |
| `flyOverhead` | bool | Whether projectile arcs over obstacles |

## Armor and Penetration Calculations

### Armor Calculation Steps

For each layer of armor (outermost first):

1. **Calculate effective armor:** `effectiveArmor = armorRating - armorPenetration`
2. **Random roll** from 0 to 1:
   - Roll < effectiveArmor / 2: **Deflect** -- damage is completely negated
   - effectiveArmor / 2 <= Roll < effectiveArmor: **Diminish** -- damage is halved
   - Roll >= effectiveArmor: **Penetrate** -- full damage passes through
3. **Sharp to Blunt conversion:** If Sharp damage is diminished or deflected at any layer, it converts to Blunt after all layers are processed
4. **Layer progression:** Remaining damage continues to next inner layer with full AP retained

### Effective Armor Formula

```
effectiveArmor = armorRating - armorPenetration
```

Note: Armor penetration is subtracted, not used as a multiplier. A 150% armor target hit with 50% AP has 100% effective armor, not 75%.

### Average Residual Damage Formula

For effective armor value `A`:

```
avgResidualDamage = max(1-A, 0) + (min(A, 1) - A/2) / 2
```

Each effective percentage point of armor gives:
- 0.5% chance to deflect entirely
- 0.5% chance to halve the damage (converted to blunt for sharp damage)

### Armor Rating Stats

| Stat | Resists |
|------|---------|
| `ArmorRating_Sharp` | Cut, Stab, Scratch, Bullet, Arrow, Bomb |
| `ArmorRating_Blunt` | Blunt, Crush, Poke |
| `ArmorRating_Heat` | Flame, Burn |

### Armor Code Example

```csharp
// Checking a pawn's armor
float sharpArmor = pawn.GetStatValue(StatDefOf.ArmorRating_Sharp);
float bluntArmor = pawn.GetStatValue(StatDefOf.ArmorRating_Blunt);
float heatArmor = pawn.GetStatValue(StatDefOf.ArmorRating_Heat);

// DamageInfo with armor penetration
DamageInfo dinfo = new DamageInfo(
    DamageDefOf.Cut,
    damageAmount: 15f,
    armorPenetration: 0.25f,
    angle: -1f,
    instigator: attackerPawn,
    hitPart: targetBodyPart,
    weapon: weaponThingDef
);
```

## Cover System

Cover provides protection by reducing hit chance:

```
Cover Types:
  - Walls: 75% cover (0.75)
  - Sandbags: 65% cover
  - Chunks: 50% cover
  - Trees: 25% cover (varies)

Hit chance reduction = cover percentage * (1 - accuracy of shooter)
```

Cover is calculated by checking cells between shooter and target for blocking objects.

## Body Part System

### BodyDef

Defines the overall body structure of a creature type.

```xml
<BodyDef>
  <defName>MyCreatureBody</defName>
  <corePart>
    <def>Torso</def>
    <height>Middle</height>
    <depth>Outside</depth>
    <parts>
      <li>
        <def>Head</def>
        <coverage>0.0806</coverage>
        <height>Top</height>
        <depth>Outside</depth>
        <parts>
          <li>
            <def>Skull</def>
            <coverage>0.18</coverage>
            <depth>Inside</depth>
            <parts>
              <li>
                <def>Brain</def>
                <coverage>0.8</coverage>
                <depth>Inside</depth>
              </li>
            </parts>
          </li>
          <li>
            <def>Eye</def>
            <customLabel>left eye</customLabel>
            <coverage>0.03</coverage>
          </li>
          <li>
            <def>Eye</def>
            <customLabel>right eye</customLabel>
            <coverage>0.03</coverage>
          </li>
        </parts>
      </li>
      <!-- More body parts... -->
    </parts>
  </corePart>
</BodyDef>
```

### BodyPartDef

Defines a specific type of body part.

```xml
<BodyPartDef>
  <defName>MyCustomOrgan</defName>
  <label>custom organ</label>
  <hitPoints>15</hitPoints>
  <permanentInjuryChanceFactor>0.5</permanentInjuryChanceFactor>
  <bleedRate>2.0</bleedRate>
  <frostbiteVulnerability>0</frostbiteVulnerability>
  <skinCovered>false</skinCovered>
  <solid>false</solid>
  <alive>true</alive>
  <beautyRelated>false</beautyRelated>
  <canSuggestAmputation>true</canSuggestAmputation>
  <tags>
    <li>FilteringTag</li>
  </tags>
</BodyPartDef>
```

### BodyPartRecord

At runtime, each body part instance is a `BodyPartRecord` linked in a tree structure:

```csharp
// Navigating body parts
BodyPartRecord torso = pawn.RaceProps.body.corePart;
List<BodyPartRecord> allParts = pawn.RaceProps.body.AllParts;

// Find a specific part
BodyPartRecord leftArm = pawn.health.hediffSet.GetNotMissingParts()
    .FirstOrDefault(p => p.def == BodyPartDefOf.Arm && p.customLabel == "left arm");

// Coverage value determines hit chance for that part
float headCoverage = headPart.coverage; // e.g., 0.0806

// Body part health
float maxHealth = partRecord.def.hitPoints;
float curHealth = pawn.health.hediffSet.GetPartHealth(partRecord);
```

### Hit Part Selection

When a body part is not specified by the attack, RimWorld selects one randomly based on **coverage** values:

```
Coverage is hierarchical and multiplicative:
  Torso: base 100% (as core)
    Head: 8.06% of total
      Brain: 8.06% * 0.8 = 6.45% (relative to head)
      Eye (left): 8.06% * 0.03 = 0.24%
```

The system also considers body part height (Top/Middle/Bottom) and depth (Outside/Inside) for directional attacks.

## Hediff System

A **Hediff** (health difference) is any modifier applied to a pawn's health: injuries, diseases, implants, drug effects, conditions, and prosthetics.

### HediffDef

```xml
<HediffDef>
  <defName>MyCustomDisease</defName>
  <hediffClass>HediffWithComps</hediffClass>
  <label>custom disease</label>
  <description>A mysterious ailment.</description>
  <lethalSeverity>1.0</lethalSeverity>
  <initialSeverity>0.01</initialSeverity>
  <maxSeverity>1.0</maxSeverity>
  <makesSickThought>true</makesSickThought>
  <tendable>true</tendable>
  <isBad>true</isBad>

  <!-- Severity stages -->
  <stages>
    <li>
      <label>minor</label>
      <minSeverity>0.0</minSeverity>
      <painOffset>0.05</painOffset>
      <capMods>
        <li>
          <capacity>Consciousness</capacity>
          <offset>-0.05</offset>
        </li>
      </capMods>
    </li>
    <li>
      <label>moderate</label>
      <minSeverity>0.4</minSeverity>
      <painOffset>0.15</painOffset>
      <vomitMtbDays>1.5</vomitMtbDays>
      <capMods>
        <li>
          <capacity>Consciousness</capacity>
          <offset>-0.15</offset>
        </li>
        <li>
          <capacity>Moving</capacity>
          <offset>-0.10</offset>
        </li>
      </capMods>
    </li>
    <li>
      <label>severe</label>
      <minSeverity>0.7</minSeverity>
      <painOffset>0.30</painOffset>
      <capMods>
        <li>
          <capacity>Consciousness</capacity>
          <offset>-0.30</offset>
        </li>
        <li>
          <capacity>Moving</capacity>
          <offset>-0.25</offset>
        </li>
      </capMods>
      <mentalStateGiverClass>MentalStateGiver</mentalStateGiverClass>
      <mentalState>Wander_Psychotic</mentalState>
      <mentalStateMtbDays>3</mentalStateMtbDays>
    </li>
  </stages>

  <!-- Components -->
  <comps>
    <li Class="HediffCompProperties_SeverityPerDay">
      <severityPerDay>0.3</severityPerDay>
    </li>
    <li Class="HediffCompProperties_Immunizable">
      <immunityPerDaySick>0.15</immunityPerDaySick>
      <immunityPerDayNotSick>0.20</immunityPerDayNotSick>
      <severityPerDayNotImmune>0.35</severityPerDayNotImmune>
      <severityPerDayImmune>-0.40</severityPerDayImmune>
    </li>
    <li Class="HediffCompProperties_Tendable">
      <severityPerDayTended>-0.15</severityPerDayTended>
    </li>
    <li Class="HediffCompProperties_Disappears">
      <disappearsAfterTicks>120000~180000</disappearsAfterTicks>
    </li>
  </comps>
</HediffDef>
```

### Hediff Class Hierarchy

```
Hediff (base)
  ├─ HediffWithComps        -- most common; supports HediffComp system
  ├─ Hediff_Injury           -- cuts, bruises, gunshots
  ├─ Hediff_MissingPart      -- amputated/destroyed body parts
  ├─ Hediff_AddedPart        -- prosthetics, bionics
  ├─ Hediff_Implant          -- implanted items
  └─ Hediff_Pregnant         -- pregnancy
```

### HediffComp Classes

| Comp | Purpose |
|------|---------|
| `HediffComp_SeverityPerDay` | Automatic severity change over time |
| `HediffComp_Immunizable` | Immunity build-up system |
| `HediffComp_Tendable` | Can be treated by doctors |
| `HediffComp_Disappears` | Auto-removes after duration |
| `HediffComp_GetsOld` | Can become permanent |
| `HediffComp_VerbGiver` | Grants combat abilities |
| `HediffComp_ChangeNeed` | Modifies need levels |
| `HediffComp_DissolveGearOnDeath` | Dissolves equipment on pawn death |
| `HediffComp_Infecter` | Chance of wound infection |
| `HediffComp_TendDuration` | Effects last for tend duration |
| `HediffComp_GetsPermanent` | Can become a permanent condition |
| `HediffComp_KillAfterDays` | Kills pawn after time |

### Stage Properties

| Property | Type | Description |
|----------|------|-------------|
| `label` | string | Stage display name |
| `minSeverity` | float | Severity threshold to enter this stage |
| `painOffset` | float | Added pain (0 to 1) |
| `painFactor` | float | Multiplier on existing pain |
| `capMods` | List | Capacity modifiers (offset/factor) |
| `statOffsets` | List | Stat modifiers |
| `vomitMtbDays` | float | Mean time between vomiting (days) |
| `mentalState` | MentalStateDef | Mental state that can trigger |
| `mentalStateMtbDays` | float | Mean time between mental breaks |
| `destroyPart` | bool | Destroy the body part at this stage |
| `hediffGivers` | List | Other hediffs that can spawn |

### Custom HediffComp

```csharp
public class HediffCompProperties_CustomEffect : HediffCompProperties
{
    public float effectStrength = 1f;
    public int tickInterval = 250;

    public HediffCompProperties_CustomEffect()
    {
        compClass = typeof(HediffComp_CustomEffect);
    }
}

public class HediffComp_CustomEffect : HediffComp
{
    public HediffCompProperties_CustomEffect Props =>
        (HediffCompProperties_CustomEffect)props;

    private int tickCounter;

    public override void CompPostTick(ref float severityAdjustment)
    {
        base.CompPostTick(ref severityAdjustment);
        tickCounter++;
        if (tickCounter >= Props.tickInterval)
        {
            tickCounter = 0;
            ApplyEffect();
        }
    }

    private void ApplyEffect()
    {
        // Custom periodic effect
        Pawn.needs?.rest?.CurLevel += 0.01f * Props.effectStrength;
    }

    public override string CompLabelInBraces =>
        $"strength: {Props.effectStrength:F1}";

    public override void CompExposeData()
    {
        base.CompExposeData();
        Scribe_Values.Look(ref tickCounter, "tickCounter", 0);
    }
}
```

### Working With Hediffs From Code

```csharp
// Add a hediff
Hediff hediff = HediffMaker.MakeHediff(
    MyHediffDefOf.MyDisease, pawn, bodyPart);
hediff.Severity = 0.5f;
pawn.health.AddHediff(hediff);

// Shorthand: add hediff to random part
pawn.health.AddHediff(HediffDefOf.Gunshot);

// Find hediffs
Hediff found = pawn.health.hediffSet
    .GetFirstHediffOfDef(MyHediffDefOf.MyDisease);

bool hasIt = pawn.health.hediffSet
    .HasHediff(MyHediffDefOf.MyDisease);

// Modify severity
found.Severity += 0.1f;

// Remove a hediff
pawn.health.RemoveHediff(found);

// Get all hediffs
List<Hediff> allHediffs = pawn.health.hediffSet.hediffs;

// Check body part health
float partHealth = pawn.health.hediffSet
    .GetPartHealth(bodyPartRecord);

// Check overall health summary
float overallHealth = pawn.health.summaryHealth.SummaryHealthPercent;
bool isDead = pawn.Dead;
bool isDowned = pawn.Downed;
float painLevel = pawn.health.hediffSet.PainTotal;
float bleedRate = pawn.health.hediffSet.BleedRateTotal;
```

## Applying Damage From Code

```csharp
// Create and apply damage
DamageInfo dinfo = new DamageInfo(
    def: DamageDefOf.Cut,
    amount: 20f,
    armorPenetration: 0.3f,
    angle: -1f,
    instigator: attackerPawn,
    hitPart: null, // null = random part
    weapon: null,
    category: DamageInfo.SourceCategory.ThingOrUnknown
);
targetThing.TakeDamage(dinfo);

// Explosion
GenExplosion.DoExplosion(
    center: position,
    map: map,
    radius: 3.9f,
    damType: DamageDefOf.Bomb,
    instigator: pawn,
    damAmount: 30,
    armorPenetration: 0.5f,
    explosionSound: null,
    weapon: null,
    projectile: null,
    intendedTarget: null,
    postExplosionSpawnThingDef: ThingDefOf.Filth_Fuel,
    postExplosionSpawnChance: 0.2f,
    postExplosionSpawnThingCount: 1,
    preExplosionSpawnThingDef: null,
    preExplosionSpawnChance: 0f,
    preExplosionSpawnThingCount: 1,
    chanceToStartFire: 0.5f,
    damageFalloff: true
);
```

## Complete Custom Weapon Example

```xml
<ThingDef ParentName="BaseMeleeWeapon_Sharp_Quality">
  <defName>Weapon_PlasmaKnife</defName>
  <label>plasma knife</label>
  <description>A knife with a superheated plasma edge.</description>
  <graphicData>
    <texPath>Things/Item/Equipment/WeaponMelee/Knife</texPath>
    <graphicClass>Graphic_Single</graphicClass>
  </graphicData>
  <techLevel>Spacer</techLevel>
  <statBases>
    <WorkToMake>15000</WorkToMake>
    <Mass>0.4</Mass>
    <MarketValue>500</MarketValue>
  </statBases>
  <equippedStatOffsets>
    <MeleeHitChance>0.5</MeleeHitChance>
  </equippedStatOffsets>
  <tools>
    <li>
      <label>edge</label>
      <capacities>
        <li>Cut</li>
      </capacities>
      <power>18</power>
      <cooldownTime>1.5</cooldownTime>
      <armorPenetration>0.40</armorPenetration>
      <extraMeleeDamages>
        <li>
          <def>Flame</def>
          <amount>5</amount>
        </li>
      </extraMeleeDamages>
    </li>
    <li>
      <label>handle</label>
      <capacities>
        <li>Blunt</li>
      </capacities>
      <power>8</power>
      <cooldownTime>1.8</cooldownTime>
    </li>
  </tools>
</ThingDef>
```
