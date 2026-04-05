# Needs System

The Needs system models pawns' basic physiological and psychological drives. Each need has a level (0.0 to 1.0) that rises and falls based on game conditions, influencing mood and behavior.

## Need Class Hierarchy

```
Need (abstract base)
  ├─ Need_Food          -- hunger tracking
  ├─ Need_Rest          -- sleep tracking
  ├─ Need_Joy           -- recreation tracking
  ├─ Need_Mood          -- composite mood from all thoughts
  ├─ Need_Beauty        -- environment aesthetics
  ├─ Need_Comfort       -- seating/bed quality
  ├─ Need_RoomSize      -- room spaciousness
  ├─ Need_Outdoors      -- time spent outside vs. inside
  ├─ Need_Chemical       -- drug addictions
  ├─ Need_Chemical_Any   -- general chemical want
  ├─ Need_Indoors       -- for undergrounder trait
  ├─ Need_Suppression   -- slave suppression (Ideology)
  ├─ Need_Authority     -- leadership authority (Royalty)
  └─ Need_MechEnergy    -- mechanoid energy (Biotech)
```

## NeedDef

A `NeedDef` declares a need type and its behavior settings in XML.

### XML Structure

```xml
<NeedDef>
  <defName>MyCustomNeed</defName>
  <needClass>MyMod.Need_MyCustom</needClass>
  <label>custom need</label>
  <description>A custom need for demonstration.</description>

  <!-- Display settings -->
  <showOnNeedList>true</showOnNeedList>
  <showForCaravanMembers>false</showForCaravanMembers>
  <showInBabyUI>false</showInBabyUI>

  <!-- Behavior settings -->
  <colonistAndPrisonersOnly>true</colonistAndPrisonersOnly>
  <colonistsOnly>false</colonistsOnly>
  <onlyIfCausedByHediff>false</onlyIfCausedByHediff>
  <neverOnPrisoner>false</neverOnPrisoner>
  <freezeWhileSleeping>false</freezeWhileSleeping>
  <freezeInMentalState>false</freezeInMentalState>

  <!-- Base level -->
  <baseLevel>0.5</baseLevel>

  <!-- Mood threshold markers -->
  <major>false</major>

  <!-- Intelligence requirement -->
  <minIntelligence>ToolUser</minIntelligence>
</NeedDef>
```

### Key NeedDef Fields

| Field | Type | Description |
|-------|------|-------------|
| `defName` | string | Unique identifier |
| `needClass` | Type | C# class implementing the need |
| `label` | string | Display name in needs tab |
| `description` | string | Tooltip text |
| `showOnNeedList` | bool | Whether to show in the needs panel |
| `colonistAndPrisonersOnly` | bool | Only applies to colonists and prisoners |
| `onlyIfCausedByHediff` | bool | Only active when a specific hediff causes it |
| `freezeWhileSleeping` | bool | Need level does not change while sleeping |
| `freezeInMentalState` | bool | Need level does not change during mental break |
| `baseLevel` | float | Default / target level |
| `minIntelligence` | Intelligence | Minimum intelligence for pawn to have this need |

## Need Base Class

The `Need` base class provides the core framework all needs share.

### Key Properties and Methods

```csharp
public abstract class Need : IExposable
{
    // The pawn who has this need
    public Pawn pawn;

    // The NeedDef this need is based on
    public NeedDef def;

    // Current need level (0.0 to 1.0)
    public float CurLevel { get; set; }

    // Current level as percentage
    public float CurLevelPercentage { get; }

    // Whether the need bar is shown when it is full
    public virtual bool ShowOnNeedList { get; }

    // Max level (usually 1.0)
    public virtual float MaxLevel { get; }

    // Called every NeedInterval (150 ticks / ~2.5 seconds)
    public abstract void NeedInterval();

    // Set the initial level when pawn is first created
    public virtual void SetInitialLevel()
    {
        CurLevel = 0.5f;
    }

    // Draw the need on the UI
    public virtual void DrawOnGUI(Rect rect, ...) { ... }

    // Tooltip info
    public virtual string GetTipString() { ... }

    // Save/load
    public virtual void ExposeData()
    {
        Scribe_Values.Look(ref curLevelInt, "curLevel", 0.5f);
    }
}
```

### NeedInterval Timing

`NeedInterval()` is called every 150 ticks (2.5 seconds at normal speed). This is the main update method for needs. Calculate fall rates accordingly:

```csharp
// Converting per-day rates to per-interval
// 1 day = 60000 ticks
// NeedInterval = 150 ticks
// Intervals per day = 60000 / 150 = 400

float fallPerDay = 0.5f;
float fallPerInterval = fallPerDay / 400f; // 0.00125 per interval
```

## Core Need Implementations

### Need_Food

Tracks hunger level. Falls over time; replenished by eating.

```
Level Thresholds:
  1.0  ─── Full
  0.7  ─── Fed (no mood effect)
  0.3  ─── Hungry (mild mood debuff)
  0.15 ─── Urgently hungry (moderate mood debuff)
  0.0  ─── Starving (severe debuff, health damage)
         → Malnutrition hediff applied
         → Eventually lethal
```

Key properties:
- `FoodFallPerTick` -- rate of hunger increase, modified by body size and metabolism
- `Starving` -- whether level is at zero
- `MalnutritionSeverityPerInterval` -- damage rate while starving
- Affected by: body size, metabolism genes, food poisoning hediff

### Need_Rest

Tracks tiredness. Falls while awake; replenished by sleeping.

```
Level Thresholds:
  1.0  ─── Rested
  0.72 ─── Slightly tired
  0.28 ─── Tired (will seek bed)
  0.14 ─── Very tired (collapse risk)
  0.0  ─── Exhausted (collapse imminent)
```

Key properties:
- `RestFallPerTick` -- modified by rest fall rate stat
- `RestRate` -- how quickly rest recovers in bed (modified by bed quality)
- Collapse chance increases dramatically below 0.14

### Need_Joy

Tracks recreation/entertainment level. Falls over time; replenished by joy activities.

```
Level Thresholds:
  1.0  ─── Maximum joy
  0.85 ─── Content
  0.50 ─── Neutral
  0.30 ─── Low joy (seeks recreation)
  0.15 ─── Very low joy (mood debuff)
  0.0  ─── No joy (significant debuff)
```

Key concepts:
- Joy has **kinds** (JoyKindDef) representing categories of entertainment
- Pawns prefer variety -- recently enjoyed joy kinds give diminishing returns
- Joy tolerance builds up, requiring more varied activities

### Need_Mood

Aggregates all active thoughts into a single mood value. Unlike other needs, mood is computed rather than tracked incrementally.

```csharp
// Mood is calculated from thoughts, not stored directly
float mood = pawn.needs.mood.CurLevel;
// Equivalent to sum of all thought mood effects + trait baseline

// Thoughts are managed by ThoughtHandler
List<Thought> thoughts = new List<Thought>();
pawn.needs.mood.thoughts.GetAllMoodThoughts(thoughts);
```

## Joy System

### JoyKindDef

Defines a category of recreational activity.

```xml
<JoyKindDef>
  <defName>MyCustomJoyKind</defName>
  <label>custom entertainment</label>
</JoyKindDef>
```

Vanilla joy kinds include:
- `Meditative` -- meditation, prayer
- `Social` -- social interactions, parties
- `Gluttonous` -- eating lavish meals, drinking
- `Gaming_Dexterity` -- chess, billiards
- `Gaming_Cerebral` -- intellectual games
- `Television` -- watching TV, tube TV
- `Music` -- playing instruments (Royalty DLC)

### JoyGiverDef

Links an activity to a joy kind and specifies how a pawn can gain joy.

```xml
<JoyGiverDef>
  <defName>MyCustomJoyGiver</defName>
  <giverClass>MyMod.JoyGiver_MyActivity</giverClass>
  <baseChance>2.0</baseChance>
  <joyKind>MyCustomJoyKind</joyKind>
  <requiredCapacities>
    <li>Manipulation</li>
  </requiredCapacities>
  <pctPawnsEverDo>0.8</pctPawnsEverDo>
  <jobDef>MyCustomJoyJob</jobDef>
  <desiredSitThing>MyMod_JoySeat</desiredSitThing>
</JoyGiverDef>
```

### Key JoyGiverDef Fields

| Field | Type | Description |
|-------|------|-------------|
| `giverClass` | Type | C# class implementing the joy giver |
| `baseChance` | float | Base selection weight (higher = more likely) |
| `joyKind` | JoyKindDef | Category of joy provided |
| `requiredCapacities` | List | Pawn capacities required |
| `pctPawnsEverDo` | float | Percentage of pawns that will ever try this (0-1) |
| `jobDef` | JobDef | The job to assign for this activity |
| `desiredSitThing` | ThingDef | Chair/seat to sit in during activity |
| `canDoWhileInBed` | bool | Whether bedridden pawns can do this |
| `needsThing` | ThingDef | Required thing to be present |

### Custom JoyGiver Implementation

```csharp
public class JoyGiver_MyActivity : JoyGiver
{
    public override Job TryGiveJob(Pawn pawn)
    {
        // Find a suitable target for the joy activity
        Thing target = FindJoyTarget(pawn);
        if (target == null)
            return null;

        return JobMaker.MakeJob(def.jobDef, target);
    }

    public override Job TryGiveJobInGatheringArea(
        Pawn pawn, IntVec3 gatheringSpot, float maxRadius = -1)
    {
        // For party/gathering contexts
        Thing target = FindJoyTargetNear(pawn, gatheringSpot, maxRadius);
        if (target == null)
            return null;

        return JobMaker.MakeJob(def.jobDef, target);
    }

    private Thing FindJoyTarget(Pawn pawn)
    {
        return GenClosest.ClosestThingReachable(
            pawn.Position, pawn.Map,
            ThingRequest.ForDef(def.needsThing ?? ThingDefOf.HorseshoesPin),
            PathEndMode.InteractionCell,
            TraverseParms.For(pawn),
            maxDistance: 9999f,
            validator: t => !t.IsForbidden(pawn)
                && pawn.CanReserve(t)
                && t.IsSociallyProper(pawn)
        );
    }
}
```

### Joy Tolerance

Pawns have a per-JoyKind tolerance that builds up as they use the same type of entertainment:

```csharp
// Joy tolerance reduces effectiveness of repeated activities
float tolerance = pawn.needs.joy.tolerances.tolerances[joyKindDef.index];
// Ranges from 0 (no tolerance) to 1 (maxed out)

// Effective joy gain = base * (1 - tolerance * 0.5)
// Tolerance falls over time when not doing that joy kind
```

## Custom Need Implementation

### Step 1: NeedDef XML

```xml
<NeedDef>
  <defName>Inspiration</defName>
  <needClass>MyMod.Need_Inspiration</needClass>
  <label>inspiration</label>
  <description>How inspired this colonist feels. Falls over time, rises from creative activities and beautiful surroundings.</description>
  <showOnNeedList>true</showOnNeedList>
  <colonistAndPrisonersOnly>true</colonistAndPrisonersOnly>
  <minIntelligence>ToolUser</minIntelligence>
</NeedDef>
```

### Step 2: Need Class

```csharp
public class Need_Inspiration : Need
{
    // Thresholds
    private const float ThresholdHighlyInspired = 0.8f;
    private const float ThresholdInspired = 0.5f;
    private const float ThresholdUninspired = 0.3f;
    private const float ThresholdCreativelyDrained = 0.1f;

    // Fall rate: 0.1 per day = 0.00025 per NeedInterval
    private const float FallRatePerDay = 0.1f;
    private const float FallPerInterval = FallRatePerDay / 400f;

    public Need_Inspiration(Pawn pawn) : base(pawn) { }

    // Current level category for mood effects
    public InspirationLevel CurCategory
    {
        get
        {
            if (CurLevel >= ThresholdHighlyInspired)
                return InspirationLevel.HighlyInspired;
            if (CurLevel >= ThresholdInspired)
                return InspirationLevel.Inspired;
            if (CurLevel >= ThresholdUninspired)
                return InspirationLevel.Neutral;
            if (CurLevel >= ThresholdCreativelyDrained)
                return InspirationLevel.Uninspired;
            return InspirationLevel.CreativelyDrained;
        }
    }

    public override void SetInitialLevel()
    {
        CurLevel = Rand.Range(0.4f, 0.7f);
    }

    // Called every 150 ticks
    public override void NeedInterval()
    {
        if (IsFrozen)
            return;

        // Base fall
        float fall = FallPerInterval;

        // Modify by environment
        Room room = pawn.GetRoom();
        if (room != null && !room.PsychologicallyOutdoors)
        {
            float beauty = room.GetStat(RoomStatDefOf.Impressiveness);
            if (beauty > 50f)
                fall -= FallPerInterval * 0.5f; // Beautiful rooms slow fall
        }

        // Artistic pawns lose inspiration slower
        int artSkill = pawn.skills?.GetSkill(SkillDefOf.Artistic)?.Level ?? 0;
        fall *= 1f - (artSkill * 0.03f); // Up to 60% reduction at skill 20

        CurLevel -= Mathf.Max(fall, 0f);
    }

    // Custom method: boost inspiration
    public void GainInspiration(float amount)
    {
        CurLevel = Mathf.Min(CurLevel + amount, 1f);
    }

    // Save/load
    public override void ExposeData()
    {
        base.ExposeData();
    }
}

public enum InspirationLevel
{
    CreativelyDrained,
    Uninspired,
    Neutral,
    Inspired,
    HighlyInspired
}
```

### Step 3: Associated ThoughtDef (Situational)

```xml
<!-- Mood effect from the custom need -->
<ThoughtDef>
  <defName>InspirationLevel</defName>
  <workerClass>MyMod.ThoughtWorker_InspirationLevel</workerClass>
  <stages>
    <li>
      <label>creatively drained</label>
      <description>I have no creative energy left.</description>
      <baseMoodEffect>-8</baseMoodEffect>
    </li>
    <li>
      <label>uninspired</label>
      <description>Nothing is sparking my creativity.</description>
      <baseMoodEffect>-3</baseMoodEffect>
    </li>
    <li>
      <label>neutral</label>
      <visible>false</visible>
      <baseMoodEffect>0</baseMoodEffect>
    </li>
    <li>
      <label>inspired</label>
      <description>I feel a creative spark!</description>
      <baseMoodEffect>5</baseMoodEffect>
    </li>
    <li>
      <label>highly inspired</label>
      <description>Ideas are flowing freely!</description>
      <baseMoodEffect>10</baseMoodEffect>
    </li>
  </stages>
</ThoughtDef>
```

### Step 4: ThoughtWorker

```csharp
public class ThoughtWorker_InspirationLevel : ThoughtWorker
{
    protected override ThoughtState CurrentStateInternal(Pawn p)
    {
        Need_Inspiration need = p.needs?.TryGetNeed<Need_Inspiration>();
        if (need == null)
            return ThoughtState.Inactive;

        return ThoughtState.ActiveAtStage((int)need.CurCategory);
    }
}
```

## Thought Stacking

Memory thoughts can stack, creating cumulative effects:

```xml
<ThoughtDef>
  <defName>AteFineSnack</defName>
  <thoughtClass>Thought_Memory</thoughtClass>
  <durationDays>0.5</durationDays>
  <stackLimit>3</stackLimit>
  <stackedEffectMultiplier>0.6</stackedEffectMultiplier>
  <stages>
    <li>
      <label>ate a fine snack</label>
      <baseMoodEffect>3</baseMoodEffect>
    </li>
  </stages>
</ThoughtDef>
```

**Stack calculation:** Each additional stack multiplies by `stackedEffectMultiplier`:
- Stack 1: +3 mood
- Stack 2: +3 + (3 * 0.6) = +4.8 mood
- Stack 3: +3 + (3 * 0.6) + (3 * 0.6 * 0.6) = +5.88 mood

## Accessing Needs From Code

```csharp
// Get a specific need
Need_Food foodNeed = pawn.needs.food;
Need_Rest restNeed = pawn.needs.rest;
Need_Joy joyNeed = pawn.needs.joy;
Need_Mood moodNeed = pawn.needs.mood;

// Get custom need
Need_Inspiration inspiration = pawn.needs.TryGetNeed<Need_Inspiration>();

// Get by NeedDef
Need need = pawn.needs.TryGetNeed(NeedDefOf.Food);

// All needs
List<Need> allNeeds = pawn.needs.AllNeeds;

// Check need levels
if (pawn.needs.food.Starving) { /* ... */ }
if (pawn.needs.rest.CurLevelPercentage < 0.14f) { /* collapse risk */ }
if (pawn.needs.joy.CurLevelPercentage < 0.15f) { /* very low joy */ }

// Modify need levels
pawn.needs.food.CurLevel += 0.5f;
pawn.needs.joy.GainJoy(0.1f, JoyKindDefOf.Social);

// Joy tolerance
pawn.needs.joy.tolerances.Notify_JoyGained(
    0.1f, JoyKindDefOf.Social);
```

## Need UI Integration

Needs are displayed in the pawn's Needs tab. Each need renders as a bar with optional threshold markers.

```csharp
// Override DrawOnGUI for custom need bar appearance
public override void DrawOnGUI(Rect rect, int maxThresholdMarkers = int.MaxValue,
    float customMargin = -1f, bool drawArrows = true, bool doTooltip = true,
    Rect? rectForTooltip = null, bool drawLabel = true)
{
    // Add custom threshold markers
    threshPercents = new List<float>
    {
        ThresholdCreativelyDrained,
        ThresholdUninspired,
        ThresholdInspired,
        ThresholdHighlyInspired
    };

    base.DrawOnGUI(rect, maxThresholdMarkers, customMargin,
        drawArrows, doTooltip, rectForTooltip, drawLabel);
}
```
