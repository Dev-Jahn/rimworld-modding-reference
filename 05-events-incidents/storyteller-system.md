# Storyteller System

The storyteller is RimWorld's AI director. It evaluates colony state each interval and decides which incidents to fire, how difficult they should be, and when to give the player breathing room. All three vanilla storytellers (Cassandra, Phoebe, Randy) share the same underlying `Storyteller` class and differ only in their `StorytellerDef` configuration.

## Storyteller Class

The `Storyteller` class is instantiated once per save game. It ticks every 1000 game ticks and orchestrates incident generation.

### Core Loop

```csharp
public class Storyteller : IExposable
{
    public StorytellerDef def;
    public DifficultyDef difficulty;
    public Difficulty difficultyValues;
    public IncidentQueue incidentQueue = new IncidentQueue();
    public StoryState storyState;

    // Called every 1000 game ticks
    public void StorytellerTick()
    {
        // 1. Process queued incidents
        incidentQueue.IncidentQueueTick();

        // 2. Generate new incidents from all comps
        foreach (FiringIncident fi in MakeIncidentsForInterval())
        {
            TryFire(fi);
        }
    }

    private IEnumerable<FiringIncident> MakeIncidentsForInterval()
    {
        // For each valid target (maps, world, caravans):
        //   For each StorytellerComp in def.comps:
        //     If enough days have passed (comp.props.minDaysPassed):
        //       Yield incidents from comp.MakeIntervalIncidents(target)
    }

    public bool TryFire(FiringIncident fi)
    {
        // Check CanFireNow and TryExecute
        // Notify target of incident occurrence
        // Return success/failure
    }
}
```

### Incident Selection Filters

Before a `StorytellerComp` incident reaches `TryFire`, several filters apply:

1. **Target eligibility**: Incident target tags must match.
2. **Difficulty constraints**: `ThreatBig` incidents are blocked if `difficulty.allowBigThreats` is false.
3. **Time gating**: Each comp has `minDaysPassed` before it begins generating incidents.
4. **Category filtering**: Only incidents in the comp's specified category are considered.

---

## StorytellerDef

`StorytellerDef` extends `Def` and contains all configuration for a storyteller personality.

### Key Fields

| Field | Type | Description |
|---|---|---|
| `listOrder` | `int` | Display order in the storyteller selection UI |
| `listVisible` | `bool` | Whether to show in the selection UI |
| `tutorialMode` | `bool` | Whether this storyteller runs the tutorial |
| `disableAdaptiveTraining` | `bool` | Disable adaptive learning hints |
| `disableAlerts` | `bool` | Disable alert notifications |
| `disablePermadeath` | `bool` | Prevent permadeath mode selection |
| `forcedDifficulty` | `DifficultyDef` | Lock to a specific difficulty (for tutorial) |
| `comps` | `List<StorytellerCompProperties>` | The component list that drives event generation |

### Difficulty Scaling Curves

These `SimpleCurve` fields shape how difficulty changes over time:

| Field | Description |
|---|---|
| `populationIntentFactorFromPopCurve` | Adjusts population intent based on current colonist count |
| `populationIntentFactorFromPopAdaptDaysCurve` | Adjusts population intent based on adaptation days |
| `pointsFactorFromDaysPassed` | Scales threat points based on colony age |
| `pointsFactorFromAdaptDays` | Scales threat points based on adaptation factor |
| `adaptDaysLossFromColonistLostByPostPopulation` | Adaptation days lost when a colonist dies |
| `adaptDaysLossFromColonistViolentlyDownedByPopulation` | Adaptation days lost when a colonist is downed |
| `adaptDaysGrowthRateCurve` | Rate at which adaptation days accumulate |

### Adaptation System

The adaptation system tracks how well the colony is doing and adjusts difficulty accordingly:

- `adaptDaysMin` / `adaptDaysMax` (default 100): Clamp range for adaptation days.
- `adaptDaysGameStartGraceDays`: Initial grace period before adaptation begins accumulating.
- Adaptation days increase over time (at a rate defined by `adaptDaysGrowthRateCurve`).
- Losing colonists reduces adaptation days, making the game temporarily easier.
- Higher adaptation days means higher threat points (harder events).

### XML Example: Cassandra Classic

```xml
<StorytellerDef>
  <defName>Cassandra</defName>
  <label>Cassandra Classic</label>
  <description>Cassandra creates story events on a classic increasing curve
  of challenge and tension.</description>
  <listOrder>1</listOrder>
  <portraitLarge>UI/HeroArt/Storytellers/Cassandra</portraitLarge>
  <portraitTiny>UI/HeroArt/Storytellers/CassandraTiny</portraitTiny>

  <adaptDaysMin>0</adaptDaysMin>
  <adaptDaysMax>100</adaptDaysMax>
  <adaptDaysGameStartGraceDays>8</adaptDaysGameStartGraceDays>

  <populationIntentFactorFromPopCurve>
    <points>
      <li>(1, 2.0)</li>
      <li>(5, 1.0)</li>
      <li>(10, 0.5)</li>
      <li>(15, 0.25)</li>
      <li>(18, 0.1)</li>
    </points>
  </populationIntentFactorFromPopCurve>

  <pointsFactorFromDaysPassed>
    <points>
      <li>(0, 0.35)</li>
      <li>(15, 1.0)</li>
      <li>(40, 1.7)</li>
      <li>(100, 2.8)</li>
    </points>
  </pointsFactorFromDaysPassed>

  <comps>
    <!-- ThreatBig on a cycle -->
    <li Class="StorytellerCompProperties_OnOffCycle">
      <category>ThreatBig</category>
      <onDays>6.0</onDays>
      <offDays>10.0</offDays>
      <minDaysPassed>14</minDaysPassed>
      <numIncidentsRange>1~2</numIncidentsRange>
      <minSpacingDays>3.5</minSpacingDays>
    </li>

    <!-- Disease on a cycle -->
    <li Class="StorytellerCompProperties_OnOffCycle">
      <category>Disease</category>
      <onDays>14.0</onDays>
      <offDays>30.0</offDays>
      <minDaysPassed>14</minDaysPassed>
      <numIncidentsRange>1~1</numIncidentsRange>
    </li>

    <!-- Random misc events via MTB -->
    <li Class="StorytellerCompProperties_CategoryMTB">
      <category>Misc</category>
      <mtbDays>5.0</mtbDays>
    </li>

    <!-- Ship chunks -->
    <li Class="StorytellerCompProperties_CategoryMTB">
      <category>ShipChunkDrop</category>
      <mtbDays>20.0</mtbDays>
    </li>

    <!-- Visitors and traders -->
    <li Class="StorytellerCompProperties_CategoryMTB">
      <category>OrbitalVisitor</category>
      <mtbDays>12.0</mtbDays>
    </li>
  </comps>
</StorytellerDef>
```

---

## StorytellerComp

`StorytellerComp` is the abstract base class for all storyteller components. Each comp is responsible for generating incidents of a specific type or category.

### Base Class

```csharp
public abstract class StorytellerComp
{
    public StorytellerCompProperties props;

    // Core method: yields incidents to fire this interval
    public virtual IEnumerable<FiringIncident> MakeIntervalIncidents(
        IIncidentTarget target)
    {
        yield break;
    }

    // Create default IncidentParms for a category and target
    public virtual IncidentParms GenerateParms(
        IncidentCategoryDef incCat, IIncidentTarget target)
    {
        return StorytellerUtility.DefaultParmsNow(incCat, target);
    }

    // Filter usable incidents from a category
    protected List<IncidentDef> UsableIncidentsInCategory(
        IncidentCategoryDef cat, IIncidentTarget target);

    // Chance modifiers
    protected float IncidentChanceFactor_CurrentPopulation(IncidentDef def);
    protected float IncidentChanceFactor_PopulationIntent(IncidentDef def);
    protected float IncidentChanceFinal(IncidentDef def);
}
```

### StorytellerCompProperties (Base)

| Field | Type | Description |
|---|---|---|
| `minDaysPassed` | `float` | Colony age requirement before this comp activates |
| `allowedTargetTags` | `List<IncidentTargetTagDef>` | Only fire on targets matching these tags |
| `disallowedTargetTags` | `List<IncidentTargetTagDef>` | Never fire on targets matching these tags |
| `minIncChancePopulationIntentFactor` | `float` | Minimum population intent factor |

---

## StorytellerComp_OnOffCycle

Generates incidents on a repeating on/off cycle. During the "on" period, a set number of incidents fire with minimum spacing. During "off," no incidents from this comp fire.

### Properties

| Field | Type | Description |
|---|---|---|
| `category` | `IncidentCategoryDef` | The incident category to select from |
| `incident` | `IncidentDef` | Specific incident to fire (overrides category) |
| `onDays` | `float` | Duration of the active period in days |
| `offDays` | `float` | Duration of the inactive period in days |
| `numIncidentsRange` | `FloatRange` | Number of incidents to fire per "on" period |
| `minSpacingDays` | `float` | Minimum days between incidents within the "on" period |
| `applyRaidBeaconThreatMtbFactor` | `bool` | Apply orbital trade beacon threat multiplier |
| `forceRaidEnemyBeforeDaysPassed` | `float` | Force enemy raids before this many days |
| `acceptFractionByDaysPassedCurve` | `SimpleCurve` | Scales acceptance based on colony age |
| `acceptPercentFactorPerThreatPointsCurve` | `SimpleCurve` | Scales acceptance based on threat points |

### How It Works

```
Timeline:  |--ON (6 days)--|--OFF (10 days)--|--ON (6 days)--|--...
                ^    ^                              ^
            incident1  incident2                 incident3
```

1. The cycle position is calculated from the current game day.
2. If the current position falls within the "on" window, the comp checks whether an incident is due.
3. The number of incidents per cycle is determined by `numIncidentsRange`.
4. Incidents must respect `minSpacingDays` between each other.
5. An incident is selected from the category (or the specific `incident` field is used).
6. Difficulty and acceptance curves are applied.

---

## StorytellerComp_RandomMain

The primary comp for Randy Random. Uses a mean-time-between (MTB) system and randomly selects incident categories.

### Properties

| Field | Type | Description |
|---|---|---|
| `mtbDays` | `float` | Mean time between incidents in days |
| `maxThreatBigIntervalDays` | `float` | Force a ThreatBig after this many days without one |
| `categoryWeights` | `List<IncidentCategoryEntry>` | Weighted category selection list |
| `randomPointsFactorRange` | `FloatRange` | Multiplier range applied to threat points |

### How It Works

```csharp
public override IEnumerable<FiringIncident> MakeIntervalIncidents(
    IIncidentTarget target)
{
    // 1. Check MTB - should an incident fire this interval?
    if (!Rand.MTBEventOccurs(Props.mtbDays, 60000f, 1000f))
        yield break;

    // 2. Choose category
    IncidentCategoryDef category = ChooseRandomCategory(target, points);

    // 3. Generate parms with randomized points
    IncidentParms parms = GenerateParms(category, target);
    parms.points *= Rand.Range(
        Props.randomPointsFactorRange.min,
        Props.randomPointsFactorRange.max);

    // 4. Select incident from category
    IncidentDef def = UsableIncidentsInCategory(category, target)
        .RandomElementByWeight(d => d.baseChance);

    // 5. Yield the firing incident
    yield return new FiringIncident(def, this, parms);
}
```

### Category Forcing

If no `ThreatBig` incident has fired within `maxThreatBigIntervalDays`, the system forces the next incident to be a big threat, regardless of random category weights.

### XML Example: Randy Random Comp

```xml
<li Class="StorytellerCompProperties_RandomMain">
  <allowedTargetTags>
    <li>Map_PlayerHome</li>
  </allowedTargetTags>
  <minDaysPassed>0</minDaysPassed>
  <mtbDays>1.2</mtbDays>
  <maxThreatBigIntervalDays>13</maxThreatBigIntervalDays>
  <randomPointsFactorRange>0.5~1.5</randomPointsFactorRange>
  <categoryWeights>
    <li>
      <category>Misc</category>
      <weight>1.0</weight>
    </li>
    <li>
      <category>ThreatBig</category>
      <weight>1.0</weight>
    </li>
    <li>
      <category>ThreatSmall</category>
      <weight>1.0</weight>
    </li>
  </categoryWeights>
</li>
```

---

## StorytellerComp_CategoryMTB

Fires incidents from a single category on a mean-time-between basis. Simpler than `RandomMain` -- no category selection, just one category with an MTB timer.

### Properties

| Field | Type | Description |
|---|---|---|
| `category` | `IncidentCategoryDef` | The single category to draw from |
| `mtbDays` | `float` | Mean time between incidents in days |
| `mtbDaysFactorByDaysPassedCurve` | `SimpleCurve` | Adjusts MTB based on colony age |

### How It Works

```csharp
public override IEnumerable<FiringIncident> MakeIntervalIncidents(
    IIncidentTarget target)
{
    float mtb = Props.mtbDays;

    // Apply time-based factor curve if configured
    if (Props.mtbDaysFactorByDaysPassedCurve != null)
    {
        float daysPassed = GenDate.DaysPassedFloat;
        mtb *= Props.mtbDaysFactorByDaysPassedCurve.Evaluate(daysPassed);
    }

    if (!Rand.MTBEventOccurs(mtb, 60000f, 1000f))
        yield break;

    IncidentDef def = UsableIncidentsInCategory(Props.category, target)
        .RandomElementByWeight(d => d.baseChance);

    if (def != null)
    {
        yield return new FiringIncident(def, this,
            GenerateParms(Props.category, target));
    }
}
```

---

## Other StorytellerComps

### StorytellerComp_SingleOnceFixed

Fires a single specific incident exactly once at a fixed day.

```xml
<li Class="StorytellerCompProperties_SingleOnceFixed">
  <incident>ShipChunkDrop</incident>
  <fireAfterDaysPassed>1</fireAfterDaysPassed>
</li>
```

### StorytellerComp_FactionInteraction

Drives faction-specific events like raids from specific factions.

### StorytellerComp_RefiringUniqueQuest

Handles quests that can re-fire periodically.

### StorytellerComp_ClassicIntro

Fires the scripted early-game introduction sequence (resource drops, visitors, first raid).

### StorytellerComp_ThreatsGenerator

Generates threats based on current colony threat level.

---

## Threat Point Calculation

`StorytellerUtility.DefaultThreatPointsNow()` calculates the current threat budget.

### Factors

1. **Colony Wealth**: Primary driver. Uses `PointsPerWealthCurve`:
   - 14,000 wealth = 0 points
   - 400,000 wealth = 2,200 points
   - 700,000 wealth = 3,600 points
   - 1,000,000 wealth = 4,200 points

2. **Free Colonists**: Each free colonist adds points via `PointsPerColonistByWealthCurve`:
   - At low wealth: ~15 points per colonist
   - At high wealth: ~200 points per colonist

3. **Combat Animals**: Trained war animals contribute `0.08 * combatPower` each.

4. **Downed/Imprisoned Colonists**: Contribute at 0.3x multiplier.

5. **Health Factor**: Injured colonists contribute less (lerp at 0.65).

6. **Difficulty Multiplier**: Applied from difficulty settings.

7. **Adaptation Factor**: Applied from `StorytellerDef.pointsFactorFromAdaptDays`.

8. **Days Passed Factor**: Applied from `StorytellerDef.pointsFactorFromDaysPassed`.

### Final Clamping

- Minimum: **35 points**
- Maximum: **20,000 points**

### Caravan Modifier

For caravans, animal combat power contributes at 0.7x the normal rate.

---

## Population Intent System

The population intent system influences which incidents fire based on whether the colony needs more or fewer colonists.

### How It Works

1. `StorytellerUtility.PopulationIntent` calculates a value from -1 (too many colonists) to +2 (needs colonists).
2. Each `IncidentDef` declares its `populationEffect` (None, Increase, Decrease).
3. `StorytellerComp.IncidentChanceFactor_PopulationIntent()` modifies incident chances:
   - High population intent (need colonists): Boosts "Increase" incidents (wanderer joins, refugee chased).
   - Low population intent (have enough): Boosts "Decrease" incidents (raids).
4. The `populationIntentFactorFromPopCurve` on the `StorytellerDef` shapes the relationship between current population and intent.

---

## Creating a Custom StorytellerComp

### Step 1: Properties Class

```csharp
using RimWorld;

namespace MyMod
{
    public class StorytellerCompProperties_CustomSchedule
        : StorytellerCompProperties
    {
        public IncidentCategoryDef category;
        public float intervalDays = 7f;
        public float pointsMultiplier = 1.0f;

        public StorytellerCompProperties_CustomSchedule()
        {
            this.compClass = typeof(StorytellerComp_CustomSchedule);
        }
    }
}
```

### Step 2: Comp Class

```csharp
using System.Collections.Generic;
using RimWorld;
using Verse;

namespace MyMod
{
    public class StorytellerComp_CustomSchedule : StorytellerComp
    {
        private StorytellerCompProperties_CustomSchedule Props
            => (StorytellerCompProperties_CustomSchedule)props;

        public override IEnumerable<FiringIncident> MakeIntervalIncidents(
            IIncidentTarget target)
        {
            float daysSinceLastIncident = /* track timing */;

            if (daysSinceLastIncident < Props.intervalDays)
                yield break;

            IncidentParms parms = GenerateParms(Props.category, target);
            parms.points *= Props.pointsMultiplier;

            List<IncidentDef> options =
                UsableIncidentsInCategory(Props.category, target);

            if (options.TryRandomElementByWeight(
                d => d.baseChance, out IncidentDef chosen))
            {
                yield return new FiringIncident(chosen, this, parms);
            }
        }
    }
}
```

### Step 3: XML Definition

```xml
<StorytellerDef>
  <defName>MyMod_CustomStoryteller</defName>
  <label>Custom Storyteller</label>
  <description>A custom storyteller with weekly scheduled events.</description>
  <listOrder>4</listOrder>
  <portraitLarge>UI/Storytellers/Custom</portraitLarge>
  <portraitTiny>UI/Storytellers/CustomTiny</portraitTiny>

  <comps>
    <li Class="MyMod.StorytellerCompProperties_CustomSchedule">
      <category>ThreatBig</category>
      <intervalDays>7.0</intervalDays>
      <pointsMultiplier>1.2</pointsMultiplier>
      <minDaysPassed>10</minDaysPassed>
    </li>

    <!-- Reuse vanilla comps for other categories -->
    <li Class="StorytellerCompProperties_CategoryMTB">
      <category>Misc</category>
      <mtbDays>4.0</mtbDays>
    </li>
  </comps>

  <populationIntentFactorFromPopCurve>
    <points>
      <li>(1, 2.0)</li>
      <li>(8, 1.0)</li>
      <li>(14, 0.3)</li>
    </points>
  </populationIntentFactorFromPopCurve>

  <pointsFactorFromDaysPassed>
    <points>
      <li>(0, 0.4)</li>
      <li>(20, 1.0)</li>
      <li>(80, 2.5)</li>
    </points>
  </pointsFactorFromDaysPassed>
</StorytellerDef>
```

---

## Difficulty Settings

The `Difficulty` class (not a Def, but serializable settings) affects storyteller behavior:

| Setting | Effect |
|---|---|
| `threatScale` | Multiplier on all threat points |
| `allowBigThreats` | Enable/disable ThreatBig incidents |
| `allowIntroThreats` | Enable/disable early-game scripted threats |
| `allowCaveHives` | Enable/disable insect hive events |
| `peacefulTemples` | No hostiles in ancient dangers |
| `allowEnemyFriendlyFire` | Whether enemies can friendly-fire each other |
| `predatorsHuntHumanlikes` | Whether animals will hunt colonists |
| `colonistMoodOffset` | Flat mood offset for all colonists |
| `raidLootPointsFactor` | Multiplier on loot dropped by raiders |
| `maintenanceCostFactor` | Building maintenance cost multiplier |

### DifficultyDef

Defines preset difficulty levels (Peaceful, Community Builder, Adventure Story, Strive to Survive, Blood and Dust, Losing Is Fun):

```xml
<DifficultyDef>
  <defName>Rough</defName>
  <label>Strive to Survive</label>
  <threatScale>1.0</threatScale>
  <allowBigThreats>true</allowBigThreats>
  <raidLootPointsFactor>1.0</raidLootPointsFactor>
  <maintenanceCostFactor>1.0</maintenanceCostFactor>
  <colonistMoodOffset>0</colonistMoodOffset>
</DifficultyDef>
```

---

## Harmony Patching the Storyteller

### Intercept Incident Generation

```csharp
[HarmonyPatch(typeof(Storyteller), "MakeIncidentsForInterval")]
public static class Patch_MakeIncidents
{
    public static IEnumerable<FiringIncident> Postfix(
        IEnumerable<FiringIncident> __result, Storyteller __instance)
    {
        foreach (FiringIncident fi in __result)
        {
            // Filter, modify, or log incidents
            Log.Message($"Storyteller generated: {fi.def.defName} " +
                        $"(points: {fi.parms.points})");
            yield return fi;
        }
    }
}
```

### Modify Threat Points

```csharp
[HarmonyPatch(typeof(StorytellerUtility),
              nameof(StorytellerUtility.DefaultThreatPointsNow))]
public static class Patch_ThreatPoints
{
    public static void Postfix(ref float __result)
    {
        // Scale threat based on custom logic
        __result *= MyModSettings.threatMultiplier;
    }
}
```
