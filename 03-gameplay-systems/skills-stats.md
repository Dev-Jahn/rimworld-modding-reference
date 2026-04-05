# Skills and Stats

The Skills and Stats systems govern pawn capabilities, work efficiency, and how modifiers from traits, equipment, hediffs, and environment combine into final values. Understanding the stat calculation pipeline is essential for creating balanced gameplay modifications.

## StatDef

A `StatDef` defines a named statistic that can be queried on things, pawns, or buildings.

### XML Structure

```xml
<StatDef>
  <defName>MyCustomStat</defName>
  <label>custom stat</label>
  <description>A custom stat for demonstration.</description>
  <category>BasicsPawn</category>
  <workerClass>MyMod.StatWorker_Custom</workerClass>

  <!-- Default value -->
  <defaultBaseValue>1.0</defaultBaseValue>

  <!-- Display formatting -->
  <toStringStyle>PercentZero</toStringStyle>
  <formatString>{0}x</formatString>
  <showIfUndefined>true</showIfUndefined>
  <showOnPawns>true</showOnPawns>
  <showOnAnimals>false</showOnAnimals>
  <showOnMechanoids>false</showOnMechanoids>
  <showOnNonWorkTables>false</showOnNonWorkTables>

  <!-- Value range -->
  <minValue>0</minValue>
  <maxValue>999999</maxValue>

  <!-- Whether higher values are better for display purposes -->
  <neverDisabled>false</neverDisabled>

  <!-- Parts system: modifiers that affect calculation -->
  <parts>
    <li Class="StatPart_Age">
      <useBiologicalYears>true</useBiologicalYears>
    </li>
  </parts>
</StatDef>
```

### Key StatDef Fields

| Field | Type | Description |
|-------|------|-------------|
| `defName` | string | Unique identifier |
| `workerClass` | Type | StatWorker subclass (default: `StatWorker`) |
| `category` | StatCategoryDef | UI grouping (BasicsPawn, Combat, Apparel, etc.) |
| `defaultBaseValue` | float | Value when no base is specified |
| `toStringStyle` | ToStringStyle | Number formatting (PercentZero, FloatTwo, etc.) |
| `minValue` / `maxValue` | float | Clamping range |
| `parts` | List | StatPart modifiers applied during calculation |
| `showOnPawns` | bool | Show in pawn info panel |
| `neverDisabled` | bool | If true, stat is always active |

### Stat Categories

| Category | Applies To | Examples |
|----------|-----------|----------|
| `BasicsPawn` | Pawns | Move speed, work speed, mental break threshold |
| `BasicsPawnImportant` | Pawns | Market value |
| `Combat` | Pawns/Weapons | Melee hit chance, shooting accuracy |
| `Apparel` | Apparel | Armor rating, insulation |
| `Building` | Buildings | Beauty, work table speed |
| `PawnWork` | Pawns | Mining speed, cooking speed, surgery chance |
| `PawnSocial` | Pawns | Social impact, trade price improvement |
| `PawnMisc` | Pawns | Comfort, rest rate |

## Stat Calculation Pipeline

The stat value flows through a defined pipeline from base value to final clamped result.

### Calculation Order

```
1. GetBaseValueFor()
   → Base value from ThingDef.statBases or defaultBaseValue

2. GetValueUnfinalized()
   a. Start with base value
   b. + Stat offsets from skills (if pawn)
   c. + Equipment offsets (equippedStatOffsets from weapon/apparel)
   d. + Hediff stat offsets
   e. + Trait stat offsets
   f. + Gene stat offsets (Biotech)
   g. + Ideo stat offsets (Ideology)
   h. × Capacity factors (for pawn capacity-dependent stats)
      Formula: num = num + ((num * capFactor - num) * clamp(weight, 0, 1))
   i. × StatPart.TransformValue() for each part in StatDef.parts

3. FinalizeValue()
   a. × Post-process curve (if any)
   b. Clamp to [minValue, maxValue]

4. Return final value
```

### The Formula in Practice

```
finalValue = clamp(
    ((baseValue + offsets) * capacityFactors * statPartFactors) * postCurve,
    minValue,
    maxValue
)
```

### Practical Example: Work Speed

```
Cooking Speed for a pawn:
  Base value:           1.0 (from StatDef default)
  + Skill offset:       +0.3 (from Cooking skill level 8)
  + Equipment offset:   +0.0 (no special gear)
  + Hediff offset:      -0.1 (one injured hand)
  + Trait offset:        +0.0 (no relevant trait)
  ─────────────────────
  Subtotal:             1.2
  × Consciousness:      ×0.9 (slight consciousness reduction)
  × Manipulation:        ×0.85 (manipulation capacity)
  ─────────────────────
  Final:                0.918 (91.8% cooking speed)
```

## StatWorker

The `StatWorker` class performs the actual stat calculation. Override it for custom computation logic.

### Default StatWorker Flow

```csharp
public class StatWorker
{
    public StatDef stat;

    // Main entry point: returns the final stat value
    public virtual float GetValue(StatRequest req, bool applyPostProcess = true)
    {
        float val = GetValueUnfinalized(req, applyPostProcess);
        FinalizeValue(req, ref val, applyPostProcess);
        return val;
    }

    // Core calculation (before min/max clamping)
    public virtual float GetValueUnfinalized(StatRequest req, bool applyPostProcess)
    {
        float val = GetBaseValueFor(req);
        // ... add offsets, multiply factors ...
        // ... apply StatParts ...
        return val;
    }

    // Clamping and post-process
    public virtual void FinalizeValue(StatRequest req, ref float val, bool applyPostProcess)
    {
        val = Mathf.Clamp(val, stat.minValue, stat.maxValue);
    }

    // Get the explanation text shown in stat tooltip
    public virtual string GetExplanationUnfinalized(StatRequest req, ToStringNumberSense sense)
    {
        // Build human-readable breakdown
    }
}
```

### Custom StatWorker

```csharp
public class StatWorker_Custom : StatWorker
{
    public override float GetValueUnfinalized(
        StatRequest req, bool applyPostProcess = true)
    {
        float baseVal = base.GetValueUnfinalized(req, applyPostProcess);

        // Custom modifier logic
        if (req.HasThing && req.Thing is Pawn pawn)
        {
            // Scale by a custom factor
            float customFactor = GetCustomFactor(pawn);
            baseVal *= customFactor;
        }

        return baseVal;
    }

    public override string GetExplanationUnfinalized(
        StatRequest req, ToStringNumberSense numberSense)
    {
        string explanation = base.GetExplanationUnfinalized(req, numberSense);

        if (req.HasThing && req.Thing is Pawn pawn)
        {
            float factor = GetCustomFactor(pawn);
            explanation += $"\nCustom factor: x{factor:F2}";
        }

        return explanation;
    }

    private float GetCustomFactor(Pawn pawn)
    {
        // e.g., based on custom hediff severity
        Hediff hediff = pawn.health.hediffSet
            .GetFirstHediffOfDef(MyHediffDefOf.PowerBoost);
        return hediff != null ? 1f + hediff.Severity : 1f;
    }
}
```

## StatPart System

`StatPart` objects modify stat values during calculation. They are listed in a StatDef's `parts` and apply transformations universally.

### StatPart Base Class

```csharp
public abstract class StatPart
{
    // Modify the stat value
    public abstract void TransformValue(StatRequest req, ref float val);

    // Provide explanation text for the info panel
    public abstract string ExplanationPart(StatRequest req);
}
```

### Vanilla StatPart Examples

| StatPart | Effect |
|----------|--------|
| `StatPart_Age` | Modifies stats based on pawn age |
| `StatPart_Health` | Modifies based on health/capacity |
| `StatPart_Mood` | Modifies based on mood level |
| `StatPart_WorkTableTemperature` | Modifies work speed based on room temperature |
| `StatPart_WorkTableOutdoors` | Penalty for outdoor workbenches |
| `StatPart_Difficulty` | Scales with game difficulty |
| `StatPart_Quality` | Scales with item quality |
| `StatPart_Stuff` | Scales with material type |
| `StatPart_BodySize` | Scales with pawn body size |
| `StatPart_NaturalNotMissingBodyPartsCoverage` | Based on body part completeness |
| `StatPart_Clothing` | Modifier from worn apparel |
| `StatPart_BedStat` | Modifier from bed quality |
| `StatPart_Light` | Modifier from light level |

### Custom StatPart

```csharp
public class StatPart_RoomBeauty : StatPart
{
    public float factorPerBeautyUnit = 0.01f;
    public float minFactor = 0.5f;
    public float maxFactor = 1.5f;

    public override void TransformValue(StatRequest req, ref float val)
    {
        if (!req.HasThing || !(req.Thing is Pawn pawn))
            return;

        Room room = pawn.GetRoom();
        if (room == null || room.PsychologicallyOutdoors)
            return;

        float beauty = room.GetStat(RoomStatDefOf.Beauty);
        float factor = Mathf.Clamp(
            1f + beauty * factorPerBeautyUnit, minFactor, maxFactor);
        val *= factor;
    }

    public override string ExplanationPart(StatRequest req)
    {
        if (!req.HasThing || !(req.Thing is Pawn pawn))
            return null;

        Room room = pawn.GetRoom();
        if (room == null || room.PsychologicallyOutdoors)
            return null;

        float beauty = room.GetStat(RoomStatDefOf.Beauty);
        float factor = Mathf.Clamp(
            1f + beauty * factorPerBeautyUnit, minFactor, maxFactor);
        return $"Room beauty ({beauty:F0}): x{factor:F2}";
    }
}
```

Usage in StatDef XML:

```xml
<StatDef>
  <defName>ResearchSpeed</defName>
  <!-- ... -->
  <parts>
    <li Class="MyMod.StatPart_RoomBeauty">
      <factorPerBeautyUnit>0.005</factorPerBeautyUnit>
      <minFactor>0.7</minFactor>
      <maxFactor>1.3</maxFactor>
    </li>
  </parts>
</StatDef>
```

## Accessing Stats From Code

```csharp
// Get a stat value for a pawn
float moveSpeed = pawn.GetStatValue(StatDefOf.MoveSpeed);
float shootAcc = pawn.GetStatValue(StatDefOf.ShootingAccuracyPawn);
float meleeDPS = pawn.GetStatValue(StatDefOf.MeleeDPS);

// Get a stat value for a thing
float marketValue = thing.GetStatValue(StatDefOf.MarketValue);
float mass = thing.GetStatValue(StatDefOf.Mass);

// Get stat with explanation
StatRequest req = StatRequest.For(pawn);
string explanation = StatDefOf.MoveSpeed.Worker
    .GetExplanationFull(req, ToStringNumberSense.Absolute, moveSpeed);

// Stat modifiers on equipment
List<StatModifier> offsets = thingDef.equippedStatOffsets;
foreach (StatModifier mod in offsets)
{
    StatDef stat = mod.stat;
    float value = mod.value;
}
```

## SkillDef and SkillRecord

### SkillDef

Skills represent learnable capabilities that improve with practice.

```xml
<SkillDef>
  <defName>MyCustomSkill</defName>
  <label>custom skill</label>
  <description>Proficiency in custom activities.</description>
  <usuallyDefinedInBackstories>false</usuallyDefinedInBackstories>
  <pawnCreatorSummaryVisible>true</pawnCreatorSummaryVisible>
  <listOrder>100</listOrder>
</SkillDef>
```

### Vanilla Skills

| Skill | Work Types | Key Stats Affected |
|-------|-----------|-------------------|
| `Shooting` | Hunting | Shooting accuracy |
| `Melee` | -- | Melee hit chance, dodge chance |
| `Construction` | Construction | Construction speed, success chance |
| `Mining` | Mining | Mining speed, mining yield |
| `Cooking` | Cooking | Cooking speed, food poison chance |
| `Plants` | Growing | Plant work speed, harvest yield |
| `Animals` | Handling | Taming chance, train chance |
| `Crafting` | Crafting, Smithing | Quality of crafted items |
| `Artistic` | Art | Sculpture quality |
| `Medicine` | Doctor | Surgery success, tend quality |
| `Social` | Warden | Trade prices, recruit speed, social impact |
| `Intellectual` | Research | Research speed |

### SkillRecord

Each pawn has a `SkillRecord` for each `SkillDef`:

```csharp
// Access a pawn's skill
SkillRecord craftSkill = pawn.skills.GetSkill(SkillDefOf.Crafting);

// Skill level (0-20)
int level = craftSkill.Level;

// Skill XP (within current level)
float xp = craftSkill.xpSinceLastLevel;
float xpForNextLevel = craftSkill.XpRequiredForCurrentLevel;

// Passion level
Passion passion = craftSkill.passion;
// Passion.None = no bonus
// Passion.Minor = 1.5x XP gain, small joy
// Passion.Major = 2.0x XP gain, larger joy

// Is the skill disabled?
bool disabled = craftSkill.TotallyDisabled;

// XP gain rates
craftSkill.Learn(100f); // Grant 100 XP
craftSkill.Learn(100f, direct: true); // Direct XP (bypasses multipliers)
```

### Learning and XP

```
XP Requirements per Level:
  Level 0→1:   1,000 XP
  Level 1→2:   2,000 XP
  Level 2→3:   3,000 XP
  ...pattern continues...
  Level 19→20: 20,000 XP

Total XP for Level 20: ~210,000 XP
```

XP gain modifiers:
- **Passion bonus:** Minor = x1.5, Major = x2.0
- **Global learning factor:** From genes, traits (Fast Learner = +75%)
- **Daily learning limit:** XP gain is reduced after earning a certain amount per day
- **Learning assistant implant:** +20% factor

### Skill Decay

Skills above level 10 slowly decay over time:

```
Decay rate = (level - 10) * decayRate
Decay only occurs while the skill is not being actively used.
```

Key details:
- Skills at level 10 or below do not decay
- Higher levels decay faster
- A "saturated" skill (recently gained lots of XP) decays slower
- Passion reduces effective decay rate
- Great Memory trait eliminates decay

```csharp
// Check for skill decay
float interval = SkillRecord.IntervalTick; // 200 ticks between checks
// Decay logic runs in SkillRecord.Interval()
```

## Trait System

### TraitDef

Traits are permanent personality/physical characteristics that modify pawn behavior and stats.

```xml
<TraitDef>
  <defName>MyCustomTrait</defName>
  <commonality>1.0</commonality>
  <conflictingTraits>
    <li>Psychopath</li>
  </conflictingTraits>
  <requiredWorkTypes>
    <li>Crafting</li>
  </requiredWorkTypes>
  <degreeDatas>
    <li>
      <label>custom positive</label>
      <description>This pawn has a positive version of the custom trait.</description>
      <degree>1</degree>
      <commonality>0.6</commonality>

      <!-- Stat modifiers -->
      <statOffsets>
        <WorkSpeedGlobal>0.15</WorkSpeedGlobal>
      </statOffsets>
      <statFactors>
        <MentalBreakThreshold>0.8</MentalBreakThreshold>
      </statFactors>

      <!-- Skill modifiers -->
      <skillGains>
        <Crafting>4</Crafting>
        <Artistic>2</Artistic>
      </skillGains>

      <!-- Social modifiers -->
      <socialData>
        <TryCreateInteractions />
      </socialData>

      <!-- Work type disabling -->
      <disabledWorkTypes />

      <!-- Mental break modifications -->
      <theOnlyAllowedMentalBreaks />
      <disallowedMentalStates />

      <!-- Needs -->
      <needs>
        <li>
          <need>Joy</need>
          <offset>0.1</offset>
        </li>
      </needs>
    </li>
    <li>
      <label>custom negative</label>
      <description>This pawn has a negative version of the custom trait.</description>
      <degree>-1</degree>
      <commonality>0.4</commonality>
      <statOffsets>
        <WorkSpeedGlobal>-0.10</WorkSpeedGlobal>
      </statOffsets>
      <statFactors>
        <MentalBreakThreshold>1.2</MentalBreakThreshold>
      </statFactors>
      <skillGains>
        <Crafting>-3</Crafting>
      </skillGains>
    </li>
  </degreeDatas>
</TraitDef>
```

### Key TraitDef Fields

| Field | Type | Description |
|-------|------|-------------|
| `commonality` | float | How often this trait appears (relative weight) |
| `conflictingTraits` | List | Traits that cannot coexist with this one |
| `requiredWorkTypes` | List | Work types the pawn must not be incapable of |
| `degreeDatas` | List | Different intensities/versions of the trait |

### TraitDegreeData Fields

| Field | Type | Description |
|-------|------|-------------|
| `label` | string | Display name for this degree |
| `description` | string | Tooltip description |
| `degree` | int | Numeric degree identifier |
| `commonality` | float | Relative weight among degrees |
| `statOffsets` | Dict | Additive stat modifiers |
| `statFactors` | Dict | Multiplicative stat modifiers |
| `skillGains` | Dict | Bonus/penalty to skill levels |
| `disabledWorkTypes` | List | Work types this degree disables |
| `thinkTree` | ThinkTreeDef | Custom behavior tree |
| `mentalStateGiverClass` | Type | Custom mental state trigger |
| `disallowedMentalStates` | List | Mental states that cannot occur |
| `needs` | List | Need level modifications |

### Trait vs. StatOffset vs. StatFactor

```
statOffsets: Added to the stat value
  Example: WorkSpeedGlobal +0.15 → final = base + 0.15

statFactors: Multiplied against the stat value
  Example: MentalBreakThreshold ×0.8 → final = base × 0.8
```

### Working With Traits From Code

```csharp
// Check if pawn has a trait
bool hasTrait = pawn.story.traits.HasTrait(TraitDefOf.Industriousness);

// Get trait with degree
Trait trait = pawn.story.traits.GetTrait(TraitDefOf.Industriousness);
if (trait != null)
{
    int degree = trait.Degree;
    // Industrious = degree 1, Lazy = degree -1
}

// Add a trait
pawn.story.traits.GainTrait(new Trait(MyTraitDefOf.MyCustomTrait, 1));

// Get all traits
List<Trait> allTraits = pawn.story.traits.allTraits;

// Check trait-specific data
TraitDegreeData degreeData = trait.CurrentData;
string label = degreeData.label;
float workSpeedOffset = degreeData.statOffsets
    ?.FirstOrDefault(m => m.stat == StatDefOf.WorkSpeedGlobal)?.value ?? 0f;

// Common trait checks
bool isPsychopath = pawn.story.traits.HasTrait(TraitDefOf.Psychopath);
bool isBeautiful = pawn.story.traits.HasTrait(TraitDefOf.Beauty)
    && pawn.story.traits.GetTrait(TraitDefOf.Beauty).Degree > 0;
bool isCannibal = pawn.story.traits.HasTrait(TraitDefOf.Cannibal);
```

### Vanilla Trait Degrees Example

| TraitDef | Degree | Label | Key Effect |
|----------|--------|-------|------------|
| `SpeedOffset` | 2 | Jogger | +0.08 MoveSpeed |
| `SpeedOffset` | 1 | Fast walker | +0.04 MoveSpeed |
| `SpeedOffset` | -1 | Slowpoke | -0.08 MoveSpeed |
| `Industriousness` | 2 | Industrious | +0.35 WorkSpeedGlobal |
| `Industriousness` | 1 | Hard worker | +0.15 WorkSpeedGlobal |
| `Industriousness` | -1 | Lazy | -0.15 WorkSpeedGlobal |
| `Industriousness` | -2 | Slothful | -0.35 WorkSpeedGlobal |
| `NaturalMood` | 2 | Sanguine | +12 MoodOffset |
| `NaturalMood` | 1 | Optimist | +6 MoodOffset |
| `NaturalMood` | -1 | Pessimist | -6 MoodOffset |
| `NaturalMood` | -2 | Depressive | -12 MoodOffset |
| `Beauty` | 2 | Beautiful | +0.4 PawnBeauty |
| `Beauty` | 1 | Pretty | +0.2 PawnBeauty |
| `Beauty` | -1 | Ugly | -0.2 PawnBeauty |
| `Beauty` | -2 | Staggeringly ugly | -0.4 PawnBeauty |

## Stat Modifier Sources Summary

All the places stats can be modified from, applied during `GetValueUnfinalized`:

| Source | Type | Example |
|--------|------|---------|
| `ThingDef.statBases` | Base | Weapon base damage |
| `Trait.statOffsets` | Offset | Industrious +35% work speed |
| `Trait.statFactors` | Factor | |
| `equippedStatOffsets` | Offset | Weapon melee hit chance bonus |
| `Hediff stage.statOffsets` | Offset | Injury reducing manipulation |
| `Hediff stage.statFactors` | Factor | |
| `Apparel.statOffsets` | Offset | Armor rating |
| `Gene.statOffsets` (Biotech) | Offset | Gene-based modifiers |
| `Gene.statFactors` (Biotech) | Factor | |
| `StatPart` | Transform | Age, health, temperature, etc. |
| `Capacity factors` | Factor | Consciousness, manipulation |
| `SkillStatMapping` | Offset | Skill level bonus |

## Integrating Custom Stats With Skills

```xml
<!-- Define a stat that scales with a skill -->
<StatDef>
  <defName>MyModdedSpeed</defName>
  <label>modded work speed</label>
  <category>PawnWork</category>
  <defaultBaseValue>1.0</defaultBaseValue>
  <toStringStyle>PercentZero</toStringStyle>
  <skillNeedOffsets>
    <li Class="SkillNeed_BaseBonus">
      <skill>Crafting</skill>
      <baseValue>0.04</baseValue>
      <bonusPerLevel>0.08</bonusPerLevel>
    </li>
  </skillNeedOffsets>
  <skillNeedFactors>
    <li Class="SkillNeed_Direct">
      <skill>Intellectual</skill>
      <valuesPerLevel>
        <li>0.5</li>  <!-- level 0 -->
        <li>0.6</li>  <!-- level 1 -->
        <li>0.7</li>  <!-- ... -->
        <li>0.8</li>
        <li>0.9</li>
        <li>1.0</li>  <!-- level 5 -->
        <!-- ... up to level 20 -->
      </valuesPerLevel>
    </li>
  </skillNeedFactors>
</StatDef>
```

### SkillNeed Types

| Type | Behavior |
|------|----------|
| `SkillNeed_BaseBonus` | `value = baseValue + bonusPerLevel * level` |
| `SkillNeed_Direct` | Direct lookup table by skill level |
