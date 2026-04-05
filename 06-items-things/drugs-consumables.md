# Drugs and Consumables

This document covers RimWorld's drug and consumable systems -- ingestible items, drug effects, addiction mechanics, tolerance, overdose, and creating custom drugs.

## Drug System Overview

RimWorld's drug system involves multiple interconnected Defs:

```
ThingDef (the drug item)
  |--- IngestibleProperties     -- How it's consumed
  |--- CompProperties_Drug      -- Addiction/tolerance config
  |--- CompProperties_Rottable  -- Spoilage (optional)
  |
  v (when ingested, triggers)
HediffDef (drug high)            -- The temporary effect
HediffDef (tolerance)            -- Accumulated tolerance
HediffDef (addiction)            -- Addiction state + withdrawal
  |
  v (references)
ChemicalDef                      -- Links all hediffs for one drug
NeedDef                          -- The craving need for addicts
ThoughtDef (high mood)           -- Mood effect during high
ThoughtDef (withdrawal mood)     -- Mood effect during withdrawal
```

## IngestibleProperties

`IngestibleProperties` controls how a pawn consumes an item. It applies to all ingestible items, not just drugs.

### Complete Field Reference

| Field | Type | Default | Description |
|---|---|---|---|
| `foodType` | `FoodTypeFlags` | -- | What kind of food this is (Plant, Meat, Meal, etc.) |
| `preferability` | `FoodPreferability` | -- | How much pawns prefer this food |
| `maxNumToIngestAtOnce` | `int` | 20 | Max items consumed per action |
| `baseIngestTicks` | `int` | 500 | Base time to consume (in ticks) |
| `chairSearchRadius` | `float` | 32 | How far to look for a chair to sit in |
| `useEatingSpeedStat` | `bool` | true | Whether eating speed stat applies |
| `joy` | `float` | 0 | Joy amount gained |
| `joyKind` | `JoyKindDef` | -- | Type of joy (Chemical, Gluttonous, etc.) |
| `nurseable` | `bool` | false | Can be nursed (eaten without manipulation) |
| `drugCategory` | `DrugCategory` | None | Drug classification |
| `tasteThought` | `ThoughtDef` | -- | Thought from eating (e.g., "Ate fine meal") |
| `specialThoughtDirect` | `ThoughtDef` | -- | Special thought when eaten directly |
| `specialThoughtAsIngredient` | `ThoughtDef` | -- | Special thought when used as ingredient |
| `ingestEffect` | `EffecterDef` | -- | Visual effect during consumption |
| `ingestSound` | `SoundDef` | -- | Sound during consumption |
| `ingestCommandString` | `string` | -- | Right-click menu text |
| `ingestReportString` | `string` | -- | Action description in log |
| `sourceDef` | `ThingDef` | -- | The source (for meals: the raw ingredient type) |
| `optimalityOffsetHumanlikes` | `float` | 0 | AI preference adjustment for humans |
| `optimalityOffsetFeedingAnimals` | `float` | 0 | AI preference adjustment for animals |
| `outcomeDoers` | `List<IngestionOutcomeDoer>` | -- | Effects triggered on ingestion |

### FoodTypeFlags

```csharp
[Flags]
public enum FoodTypeFlags
{
    None              = 0,
    VegetableOrFruit  = 1,
    Meat              = 2,
    Fluid             = 4,
    Corpse            = 8,
    Seed              = 16,
    AnimalProduct     = 32,
    Plant             = 64,
    Tree              = 128,
    Meal              = 256,
    Processed         = 512,
    Liquor            = 1024,
    Kibble            = 2048,
    OvumUnfertilized  = 4096,
    OvumFertilized    = 8192,
}
```

### FoodPreferability

```csharp
public enum FoodPreferability
{
    Undefined,
    NeverForNutrition,   // Not food (drugs, medicine)
    DesperateOnly,       // Only eaten when starving
    DesperateOnlyForHumanlikes,
    RawBad,              // Raw meat, raw plants
    RawTasty,            // Berries, fruit
    MealAwful,           // Nutrient paste
    MealSimple,          // Simple meals
    MealFine,            // Fine meals
    MealLavish,          // Lavish meals
}
```

### DrugCategory

```csharp
public enum DrugCategory
{
    None,     // Not a drug
    Medical,  // Medicine, penoxycyline
    Social,   // Beer, smokeleaf, ambrosia
    Hard,     // Flake, yayo, go-juice, wake-up
}
```

## Ingestion Outcome Doers

`IngestionOutcomeDoer` subclasses define what happens when a drug is consumed. They are listed in the `outcomeDoers` field of `IngestibleProperties`.

### IngestionOutcomeDoer_GiveHediff

The most common -- applies a hediff (health condition) to the pawn:

```xml
<outcomeDoers>
  <li Class="IngestionOutcomeDoer_GiveHediff">
    <hediffDef>SmokeleafHigh</hediffDef>
    <severity>0.50</severity>
    <toleranceChemical>Smokeleaf</toleranceChemical>
    <!-- severity is reduced by tolerance level when toleranceChemical is set -->
  </li>
</outcomeDoers>
```

### IngestionOutcomeDoer_GiveHediff (Tolerance Buildup)

A second outcomeDoer is typically added for tolerance:

```xml
<outcomeDoers>
  <!-- Primary effect -->
  <li Class="IngestionOutcomeDoer_GiveHediff">
    <hediffDef>SmokeleafHigh</hediffDef>
    <severity>0.50</severity>
    <toleranceChemical>Smokeleaf</toleranceChemical>
  </li>
  <!-- Tolerance buildup -->
  <li Class="IngestionOutcomeDoer_GiveHediff">
    <hediffDef>SmokeleafTolerance</hediffDef>
    <severity>0.040</severity>
    <divideByBodySize>true</divideByBodySize>
  </li>
</outcomeDoers>
```

### IngestionOutcomeDoer_OffsetNeed

Directly modifies a need:

```xml
<li Class="IngestionOutcomeDoer_OffsetNeed">
  <need>Rest</need>
  <offset>0.4</offset>
</li>
```

### IngestionOutcomeDoer_OffsetPsyfocus

Modifies psyfocus (for Royalty DLC):

```xml
<li Class="IngestionOutcomeDoer_OffsetPsyfocus">
  <offset>0.15</offset>
</li>
```

## CompDrug -- Drug Properties

`CompProperties_Drug` defines the addiction and tolerance mechanics for a drug:

```xml
<comps>
  <li Class="CompProperties_Drug">
    <chemical>Smokeleaf</chemical>           <!-- ChemicalDef reference -->
    <addictiveness>0.020</addictiveness>     <!-- Chance per use (0.0 to 1.0) -->
    <minToleranceToAddict>0.15</minToleranceToAddict>  <!-- Minimum tolerance before addiction possible -->
    <existingAddictionSeverityOffset>0.20</existingAddictionSeverityOffset>  <!-- Resets withdrawal progress -->
    <needLevelOffset>1</needLevelOffset>     <!-- How much need is satisfied per use -->
    <isCombatEnhancingDrug>false</isCombatEnhancingDrug>
    <overdoseSeverityOffset>(0.18, 0.35)</overdoseSeverityOffset>  <!-- Overdose severity range -->
    <largeOverdoseChance>0.01</largeOverdoseChance>  <!-- Chance of massive overdose -->
    <listOrder>20</listOrder>                <!-- UI display order -->
  </li>
</comps>
```

### Key CompProperties_Drug Fields

| Field | Type | Description |
|---|---|---|
| `chemical` | `ChemicalDef` | The chemical this drug belongs to |
| `addictiveness` | `float` | Base chance of addiction per use (0-1) |
| `minToleranceToAddict` | `float` | Tolerance threshold required before addiction is possible |
| `existingAddictionSeverityOffset` | `float` | How much severity is added to existing addiction |
| `needLevelOffset` | `float` | How much the drug need is satisfied |
| `overdoseSeverityOffset` | `FloatRange` | Range of overdose severity added per use |
| `largeOverdoseChance` | `float` | Chance of a major overdose (potentially fatal) |
| `isCombatEnhancingDrug` | `bool` | Used by AI for combat drug policies |
| `listOrder` | `int` | Display order in drug policy UI |

## ChemicalDef

`ChemicalDef` ties together all the hediffs for a single chemical substance:

```xml
<ChemicalDef>
  <defName>Smokeleaf</defName>
  <label>smokeleaf</label>
  <addictionHediff>SmokeleafAddiction</addictionHediff>    <!-- HediffDef -->
  <toleranceHediff>SmokeleafTolerance</toleranceHediff>    <!-- HediffDef -->
  <onGeneratedAddictedToleranceChance>0.8</onGeneratedAddictedToleranceChance>
  <onGeneratedAddictedEvents>                              <!-- For generated addicted pawns -->
    <li>
      <hediff>SmokeleafTolerance</hediff>
      <chance>0.4</chance>
      <severityRange>(0.1, 0.8)</severityRange>
    </li>
  </onGeneratedAddictedEvents>
</ChemicalDef>
```

## Addiction System

### Addiction Hediff

The addiction hediff manages the addiction state, including active addiction and withdrawal:

```xml
<HediffDef ParentName="AddictionBase">
  <defName>SmokeleafAddiction</defName>
  <hediffClass>Hediff_Addiction</hediffClass>
  <label>smokeleaf dependence</label>
  <causesNeed>Chemical_Smokeleaf</causesNeed>  <!-- NeedDef reference -->
  <comps>
    <li Class="HediffCompProperties_SeverityPerDay">
      <severityPerDay>-0.0333</severityPerDay>  <!-- Addiction slowly fades -->
    </li>
  </comps>
  <stages>
    <!-- Stage 0: Actively using (need is satisfied) -->
    <li>
    </li>
    <!-- Stage 1: Withdrawal (need is not satisfied) -->
    <li>
      <label>withdrawal</label>
      <socialFightChanceFactor>2.0</socialFightChanceFactor>
      <capMods>
        <li>
          <capacity>Consciousness</capacity>
          <offset>-0.20</offset>
        </li>
        <li>
          <capacity>Moving</capacity>
          <offset>-0.15</offset>
        </li>
      </capMods>
      <mentalStateGivers>
        <li>
          <mentalState>Binging_DrugMajor</mentalState>
          <mtbDays>40</mtbDays>
        </li>
      </mentalStateGivers>
      <statOffsets>
        <MentalBreakThreshold>0.10</MentalBreakThreshold>
      </statOffsets>
    </li>
  </stages>
</HediffDef>
```

### NeedDef for Addiction

The addiction creates a need that must be satisfied:

```xml
<NeedDef ParentName="DrugAddictionNeedBase">
  <defName>Chemical_Smokeleaf</defName>
  <needClass>Need_Chemical</needClass>
  <label>smokeleaf</label>
  <description>Because of a smokeleaf dependence, this person needs to regularly 
    consume smokeleaf to avoid withdrawal symptoms.</description>
  <listPriority>25</listPriority>
</NeedDef>
```

`Need_Chemical` automatically drains over time. When it reaches zero, the addiction HediffDef transitions from stage 0 (satisfied) to stage 1 (withdrawal).

### Addiction Flow

```
Pawn takes drug
  |
  v
Check addictiveness chance
  |--- Roll > addictiveness: No addiction
  |--- Roll <= addictiveness AND tolerance >= minToleranceToAddict:
        |
        v
     Apply addiction HediffDef
        |
        v
     Create NeedDef (chemical need)
        |
        v
     Need drains over time --> Need = 0 --> Withdrawal stage
        |
        v
     Taking drug again --> needLevelOffset refills need
        |
        v
     Addiction severity slowly decreases (-severityPerDay)
        |--- Severity > 0: Still addicted
        |--- Severity = 0: Addiction cured
```

## Tolerance System

Tolerance reduces the effectiveness of a drug over repeated use:

```xml
<HediffDef ParentName="DrugToleranceBase">
  <defName>SmokeleafTolerance</defName>
  <label>smokeleaf tolerance</label>
  <comps>
    <!-- Tolerance decays over time -->
    <li Class="HediffCompProperties_SeverityPerDay">
      <severityPerDay>-0.015</severityPerDay>
    </li>
    <!-- Links to the chemical for drug effect reduction -->
    <li Class="HediffCompProperties_DrugEffectFactor">
      <chemical>Smokeleaf</chemical>
    </li>
  </comps>
</HediffDef>
```

### How Tolerance Affects Drug Effects

When `toleranceChemical` is set on an `IngestionOutcomeDoer_GiveHediff`, the severity of the applied hediff is reduced based on current tolerance level:

```
Effective severity = base severity * (1 - tolerance factor)
```

### Tolerance Thresholds

- Below `minToleranceToAddict`: Addiction is impossible regardless of addictiveness roll.
- Above threshold: Each use rolls for addiction.
- High tolerance: Drug effects are significantly reduced.

## Overdose Mechanics

### Standard Overdose

Each drug use adds to the `DrugOverdose` hediff based on `overdoseSeverityOffset`:

```xml
<overdoseSeverityOffset>(0.18, 0.35)</overdoseSeverityOffset>
```

The overdose hediff has severity stages:
- **Minor** (0.0-0.5): No effects
- **Moderate** (0.5-0.7): Consciousness penalty
- **Severe** (0.7-0.85): Major consciousness and breathing penalty
- **Extreme** (0.85-1.0): Risk of death, liver damage

### Large Overdose

`largeOverdoseChance` triggers a massive overdose that can be immediately fatal:

```xml
<largeOverdoseChance>0.015</largeOverdoseChance>  <!-- 1.5% chance -->
```

### Safe Use Interval

Drugs define a "safe use interval" that determines how often they can be taken without risk:

```
Social drugs: Typically every 2 days
Hard drugs: No safe interval (always risky)
Medical drugs: Usage-dependent
```

## Drug Policy System

`DrugPolicyDef` defines preset drug policies that control automatic drug use:

```csharp
public class DrugPolicyEntry
{
    public ThingDef drug;
    public bool allowedForAddiction;     // Allow for managing addiction
    public bool allowedForJoy;           // Allow for recreation
    public bool allowScheduled;          // Allow scheduled doses
    public float daysFrequency;          // Minimum days between doses
    public float onlyIfMoodBelow;        // Only take if mood below this
    public float onlyIfJoyBelow;         // Only take if joy below this
}
```

## Drug Effect HediffDef

The "high" hediff defines what happens while the drug is active:

```xml
<HediffDef>
  <defName>SmokeleafHigh</defName>
  <hediffClass>HediffWithComps</hediffClass>
  <label>stoned on smokeleaf</label>
  <defaultLabelColor>(1,0,0.5)</defaultLabelColor>
  <scenarioCanAdd>true</scenarioCanAdd>
  <maxSeverity>1.0</maxSeverity>
  <isBad>false</isBad>
  <comps>
    <!-- Effect wears off over time -->
    <li Class="HediffCompProperties_SeverityPerDay">
      <severityPerDay>-1.0</severityPerDay>  <!-- Lasts ~1 day -->
    </li>
  </comps>
  <stages>
    <li>
      <painFactor>0.8</painFactor>           <!-- 20% pain reduction -->
      <hungerRateFactor>1.3</hungerRateFactor>  <!-- 30% more hungry -->
      <capMods>
        <li>
          <capacity>Consciousness</capacity>
          <offset>-0.30</offset>             <!-- Reduced consciousness -->
        </li>
        <li>
          <capacity>Moving</capacity>
          <offset>-0.10</offset>             <!-- Reduced movement -->
        </li>
      </capMods>
      <statOffsets>
        <RestFallRateFactor>0.1</RestFallRateFactor>
      </statOffsets>
    </li>
  </stages>
</HediffDef>

<!-- Associated mood thought -->
<ThoughtDef>
  <defName>SmokeleafHigh</defName>
  <workerClass>ThoughtWorker_Hediff</workerClass>
  <hediff>SmokeleafHigh</hediff>
  <validWhileDespawned>true</validWhileDespawned>
  <stages>
    <li>
      <label>stoned on smokeleaf</label>
      <description>I'm feeling pretty relaxed. Everything seems more peaceful.</description>
      <baseMoodEffect>13</baseMoodEffect>
    </li>
  </stages>
</ThoughtDef>
```

## Custom Drug Creation Guide

### Step 1: Define the ChemicalDef

```xml
<ChemicalDef>
  <defName>MyDrugChemical</defName>
  <label>my drug</label>
  <addictionHediff>MyDrugAddiction</addictionHediff>
  <toleranceHediff>MyDrugTolerance</toleranceHediff>
  <onGeneratedAddictedToleranceChance>0.8</onGeneratedAddictedToleranceChance>
</ChemicalDef>
```

### Step 2: Define the NeedDef

```xml
<NeedDef ParentName="DrugAddictionNeedBase">
  <defName>Chemical_MyDrug</defName>
  <needClass>Need_Chemical</needClass>
  <label>my drug</label>
  <description>Because of addiction, this person needs my drug regularly.</description>
  <listPriority>30</listPriority>
</NeedDef>
```

### Step 3: Define the Drug Item (ThingDef)

```xml
<ThingDef ParentName="DrugBase">
  <defName>MyDrug</defName>
  <label>my drug</label>
  <description>A custom drug with moderate effects.</description>
  <graphicData>
    <texPath>Things/Item/Drug/MyDrug</texPath>
    <graphicClass>Graphic_StackCount</graphicClass>
  </graphicData>
  <socialPropernessMatters>true</socialPropernessMatters>
  <tickerType>Rare</tickerType>
  <statBases>
    <MarketValue>25</MarketValue>
    <Mass>0.05</Mass>
    <DeteriorationRate>2</DeteriorationRate>
  </statBases>
  <techLevel>Industrial</techLevel>
  <ingestible>
    <baseIngestTicks>150</baseIngestTicks>
    <chairSearchRadius>0</chairSearchRadius>
    <preferability>NeverForNutrition</preferability>
    <foodType>Processed</foodType>
    <joyKind>Chemical</joyKind>
    <joy>0.40</joy>
    <drugCategory>Hard</drugCategory>
    <outcomeDoers>
      <!-- Primary high effect -->
      <li Class="IngestionOutcomeDoer_GiveHediff">
        <hediffDef>MyDrugHigh</hediffDef>
        <severity>0.75</severity>
        <toleranceChemical>MyDrugChemical</toleranceChemical>
      </li>
      <!-- Tolerance buildup -->
      <li Class="IngestionOutcomeDoer_GiveHediff">
        <hediffDef>MyDrugTolerance</hediffDef>
        <severity>0.045</severity>
        <divideByBodySize>true</divideByBodySize>
      </li>
    </outcomeDoers>
  </ingestible>
  <comps>
    <li Class="CompProperties_Drug">
      <chemical>MyDrugChemical</chemical>
      <addictiveness>0.05</addictiveness>
      <minToleranceToAddict>0.10</minToleranceToAddict>
      <existingAddictionSeverityOffset>0.20</existingAddictionSeverityOffset>
      <needLevelOffset>1</needLevelOffset>
      <overdoseSeverityOffset>(0.18, 0.35)</overdoseSeverityOffset>
      <largeOverdoseChance>0.01</largeOverdoseChance>
      <listOrder>30</listOrder>
    </li>
  </comps>
  <recipeMaker>
    <researchPrerequisite>DrugProduction</researchPrerequisite>
    <recipeUsers>
      <li>DrugLab</li>
    </recipeUsers>
    <workAmount>600</workAmount>
  </recipeMaker>
  <costList>
    <Neutroamine>2</Neutroamine>
  </costList>
</ThingDef>
```

### Step 4: Define the High HediffDef

```xml
<HediffDef>
  <defName>MyDrugHigh</defName>
  <hediffClass>HediffWithComps</hediffClass>
  <label>my drug high</label>
  <defaultLabelColor>(1, 0.5, 0)</defaultLabelColor>
  <scenarioCanAdd>true</scenarioCanAdd>
  <maxSeverity>1.0</maxSeverity>
  <isBad>false</isBad>
  <comps>
    <li Class="HediffCompProperties_SeverityPerDay">
      <severityPerDay>-1.5</severityPerDay>  <!-- Wears off in ~16 hours -->
    </li>
  </comps>
  <stages>
    <li>
      <painFactor>0.5</painFactor>
      <capMods>
        <li>
          <capacity>Consciousness</capacity>
          <offset>-0.10</offset>
        </li>
        <li>
          <capacity>Moving</capacity>
          <offset>0.15</offset>
        </li>
      </capMods>
      <statOffsets>
        <WorkSpeedGlobal>0.10</WorkSpeedGlobal>
      </statOffsets>
    </li>
  </stages>
</HediffDef>

<ThoughtDef>
  <defName>MyDrugHigh</defName>
  <workerClass>ThoughtWorker_Hediff</workerClass>
  <hediff>MyDrugHigh</hediff>
  <validWhileDespawned>true</validWhileDespawned>
  <stages>
    <li>
      <label>my drug high</label>
      <description>Feeling energized and focused.</description>
      <baseMoodEffect>8</baseMoodEffect>
    </li>
  </stages>
</ThoughtDef>
```

### Step 5: Define the Tolerance HediffDef

```xml
<HediffDef ParentName="DrugToleranceBase">
  <defName>MyDrugTolerance</defName>
  <label>my drug tolerance</label>
  <comps>
    <li Class="HediffCompProperties_SeverityPerDay">
      <severityPerDay>-0.020</severityPerDay>
    </li>
    <li Class="HediffCompProperties_DrugEffectFactor">
      <chemical>MyDrugChemical</chemical>
    </li>
  </comps>
  <hediffGivers>
    <li Class="HediffGiver_RandomDrugEffect">
      <hediff>ChemicalDamageSevere</hediff>
      <baseMtbDays>120</baseMtbDays>
      <minSeverity>0.50</minSeverity>
      <partsToAffect>
        <li>Kidney</li>
      </partsToAffect>
      <countToAffect>1</countToAffect>
    </li>
  </hediffGivers>
</HediffDef>
```

### Step 6: Define the Addiction HediffDef

```xml
<HediffDef ParentName="AddictionBase">
  <defName>MyDrugAddiction</defName>
  <hediffClass>Hediff_Addiction</hediffClass>
  <label>my drug addiction</label>
  <causesNeed>Chemical_MyDrug</causesNeed>
  <comps>
    <li Class="HediffCompProperties_SeverityPerDay">
      <severityPerDay>-0.045</severityPerDay>  <!-- Takes ~22 days to cure -->
    </li>
  </comps>
  <stages>
    <!-- Stage 0: Satisfied (need is above threshold) -->
    <li>
    </li>
    <!-- Stage 1: Withdrawal -->
    <li>
      <label>withdrawal</label>
      <painFactor>1.5</painFactor>
      <socialFightChanceFactor>2.5</socialFightChanceFactor>
      <capMods>
        <li>
          <capacity>Consciousness</capacity>
          <offset>-0.20</offset>
        </li>
        <li>
          <capacity>Moving</capacity>
          <offset>-0.20</offset>
        </li>
        <li>
          <capacity>Manipulation</capacity>
          <offset>-0.15</offset>
        </li>
      </capMods>
      <mentalStateGivers>
        <li>
          <mentalState>Binging_DrugMajor</mentalState>
          <mtbDays>30</mtbDays>
        </li>
      </mentalStateGivers>
    </li>
  </stages>
</HediffDef>

<!-- Withdrawal mood effect -->
<ThoughtDef>
  <defName>MyDrugWithdrawal</defName>
  <workerClass>ThoughtWorker_Hediff</workerClass>
  <hediff>MyDrugAddiction</hediff>
  <validWhileDespawned>true</validWhileDespawned>
  <stages>
    <!-- Stage 0: Satisfied - no thought -->
    <li>
      <visible>false</visible>
    </li>
    <!-- Stage 1: Withdrawal -->
    <li>
      <label>my drug withdrawal</label>
      <description>My body aches for the drug. Everything feels wrong without it.</description>
      <baseMoodEffect>-15</baseMoodEffect>
    </li>
  </stages>
</ThoughtDef>
```

## Vanilla Drug Reference

### Drug Parameters Comparison

| Drug | Category | Addictiveness | Min Tolerance | Overdose Range | Safe Interval |
|---|---|---|---|---|---|
| Beer | Social | 0.010 | 0.15 | (0.08, 0.14) | 1 day |
| Smokeleaf | Social | 0.020 | 0.15 | -- | 2 days |
| Ambrosia | Social | 0.010 | 0.15 | -- | 1 day |
| Psychite tea | Social | 0.020 | -- | -- | 2 days |
| Flake | Hard | 0.050 | 0 | (0.18, 0.35) | -- |
| Yayo | Hard | 0.010 | 0 | (0.18, 0.35) | -- |
| Go-juice | Hard | 0.026 | 0 | (0.18, 0.35) | -- |
| Wake-up | Hard | 0.020 | 0 | (0.18, 0.35) | -- |
| Penoxycyline | Medical | 0 | -- | -- | 5 days |

## Food and Non-Drug Consumables

Non-drug food items also use `IngestibleProperties` but without the drug-specific components:

### Simple Food Item

```xml
<ThingDef ParentName="ResourceBase">
  <defName>CustomFood</defName>
  <label>custom food</label>
  <thingClass>ThingWithComps</thingClass>
  <graphicData>
    <texPath>Things/Item/Resource/CustomFood</texPath>
    <graphicClass>Graphic_StackCount</graphicClass>
  </graphicData>
  <statBases>
    <MarketValue>5</MarketValue>
    <Mass>0.03</Mass>
    <Nutrition>0.2</Nutrition>
    <FoodPoisonChanceFixedHuman>0.02</FoodPoisonChanceFixedHuman>
  </statBases>
  <ingestible>
    <foodType>VegetableOrFruit</foodType>
    <preferability>RawTasty</preferability>
    <tasteThought>AteRawFood</tasteThought>
    <ingestEffect>EatVegetarian</ingestEffect>
    <ingestSound>RawVegetable_Eat</ingestSound>
  </ingestible>
  <comps>
    <li Class="CompProperties_Rottable">
      <daysToRotStart>14</daysToRotStart>
      <rotDestroys>true</rotDestroys>
    </li>
  </comps>
  <thingCategories>
    <li>PlantFoodRaw</li>
  </thingCategories>
</ThingDef>
```

### CompRottable

Controls food spoilage:

```xml
<li Class="CompProperties_Rottable">
  <daysToRotStart>4</daysToRotStart>       <!-- Days until rotting begins -->
  <rotDestroys>true</rotDestroys>          <!-- Destroyed when fully rotten -->
  <rotDamagePerDay>40</rotDamagePerDay>    <!-- Damage per day while rotting -->
  <daysToDessicated>999</daysToDessicated> <!-- Days until dessication -->
  <disableIfHatcher>true</disableIfHatcher>
</li>
```

Refrigeration (temperature below 0C) pauses rot progress. Freezing stops it completely.

## Complete Vanilla Drug Example: Ambrosia

For reference, here is the complete Ambrosia drug definition as it appears in vanilla RimWorld, showing all interconnected Defs in a single file:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>

  <!-- Item Definition -->
  <ThingDef ParentName="DrugBase">
    <defName>Ambrosia</defName>
    <label>ambrosia</label>
    <description>A soft, rare fruit that produces a subtle chemical high.</description>
    <tradeability>Sellable</tradeability>
    <socialPropernessMatters>true</socialPropernessMatters>
    <tickerType>Rare</tickerType>
    <graphicData>
      <texPath>Things/Item/Drug/Ambrosia</texPath>
      <graphicClass>Graphic_StackCount</graphicClass>
    </graphicData>
    <statBases>
      <MarketValue>15</MarketValue>
      <Mass>0.1</Mass>
      <DeteriorationRate>4</DeteriorationRate>
      <Nutrition>0.2</Nutrition>
    </statBases>
    <techLevel>Neolithic</techLevel>
    <ingestible>
      <baseIngestTicks>100</baseIngestTicks>
      <chairSearchRadius>4</chairSearchRadius>
      <preferability>DesperateOnly</preferability>
      <foodType>VegetableOrFruit</foodType>
      <joyKind>Chemical</joyKind>
      <joy>0.5</joy>
      <nurseable>true</nurseable>
      <drugCategory>Social</drugCategory>
      <outcomeDoers>
        <li Class="IngestionOutcomeDoer_GiveHediff">
          <hediffDef>AmbrosiaHigh</hediffDef>
          <severity>0.50</severity>
          <toleranceChemical>Ambrosia</toleranceChemical>
        </li>
        <li Class="IngestionOutcomeDoer_GiveHediff">
          <hediffDef>AmbrosiaTolerance</hediffDef>
          <severity>0.032</severity>
          <divideByBodySize>true</divideByBodySize>
        </li>
      </outcomeDoers>
    </ingestible>
    <comps>
      <li Class="CompProperties_Rottable">
        <daysToRotStart>30</daysToRotStart>
        <rotDestroys>true</rotDestroys>
      </li>
      <li Class="CompProperties_Drug">
        <chemical>Ambrosia</chemical>
        <addictiveness>0.010</addictiveness>
        <minToleranceToAddict>0.15</minToleranceToAddict>
        <existingAddictionSeverityOffset>0.1</existingAddictionSeverityOffset>
        <needLevelOffset>1</needLevelOffset>
        <listOrder>30</listOrder>
      </li>
    </comps>
  </ThingDef>

  <!-- High Effect -->
  <HediffDef>
    <defName>AmbrosiaHigh</defName>
    <hediffClass>HediffWithComps</hediffClass>
    <label>ambrosia warmth</label>
    <defaultLabelColor>(1,0,0.5)</defaultLabelColor>
    <maxSeverity>1.0</maxSeverity>
    <isBad>false</isBad>
    <comps>
      <li Class="HediffCompProperties_SeverityPerDay">
        <severityPerDay>-0.75</severityPerDay>
      </li>
    </comps>
    <stages><li/></stages>
  </HediffDef>

  <!-- High Mood Thought -->
  <ThoughtDef>
    <defName>AmbrosiaHigh</defName>
    <workerClass>ThoughtWorker_Hediff</workerClass>
    <hediff>AmbrosiaHigh</hediff>
    <validWhileDespawned>true</validWhileDespawned>
    <stages>
      <li>
        <label>ambrosia warmth</label>
        <description>That ambrosia gives energy and relaxation.</description>
        <baseMoodEffect>5</baseMoodEffect>
      </li>
    </stages>
  </ThoughtDef>

  <!-- Chemical Definition -->
  <ChemicalDef>
    <defName>Ambrosia</defName>
    <label>ambrosia</label>
    <addictionHediff>AmbrosiaAddiction</addictionHediff>
    <toleranceHediff>AmbrosiaTolerance</toleranceHediff>
    <onGeneratedAddictedToleranceChance>0.8</onGeneratedAddictedToleranceChance>
  </ChemicalDef>

  <!-- Addiction Need -->
  <NeedDef ParentName="DrugAddictionNeedBase">
    <defName>Chemical_Ambrosia</defName>
    <needClass>Need_Chemical</needClass>
    <label>ambrosia</label>
    <description>This person needs ambrosia to avoid withdrawal.</description>
    <listPriority>20</listPriority>
  </NeedDef>

  <!-- Tolerance -->
  <HediffDef ParentName="DrugToleranceBase">
    <defName>AmbrosiaTolerance</defName>
    <label>ambrosia tolerance</label>
    <comps>
      <li Class="HediffCompProperties_SeverityPerDay">
        <severityPerDay>-0.020</severityPerDay>
      </li>
      <li Class="HediffCompProperties_DrugEffectFactor">
        <chemical>Ambrosia</chemical>
      </li>
    </comps>
  </HediffDef>

  <!-- Addiction -->
  <HediffDef ParentName="AddictionBase">
    <defName>AmbrosiaAddiction</defName>
    <hediffClass>Hediff_Addiction</hediffClass>
    <label>ambrosia addiction</label>
    <causesNeed>Chemical_Ambrosia</causesNeed>
    <comps>
      <li Class="HediffCompProperties_SeverityPerDay">
        <severityPerDay>-0.1</severityPerDay>
      </li>
    </comps>
    <stages>
      <li/>
      <li><label>withdrawal</label></li>
    </stages>
  </HediffDef>

  <!-- Withdrawal Mood -->
  <ThoughtDef>
    <defName>AmbrosiaWithdrawal</defName>
    <workerClass>ThoughtWorker_Hediff</workerClass>
    <hediff>AmbrosiaAddiction</hediff>
    <validWhileDespawned>true</validWhileDespawned>
    <stages>
      <li><visible>false</visible></li>
      <li>
        <label>ambrosia withdrawal</label>
        <description>Everything feels heavy and cold.</description>
        <baseMoodEffect>-10</baseMoodEffect>
      </li>
    </stages>
  </ThoughtDef>

</Defs>
```

This complete example demonstrates how all the Defs interconnect to form a single drug's mechanics: the item, its effects, tolerance, addiction, withdrawal, and mood impacts.
