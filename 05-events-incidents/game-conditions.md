# Game Conditions

Game conditions are persistent environmental effects that alter gameplay for their duration. They are the backing mechanism for events like eclipses, toxic fallout, heat waves, cold snaps, and psychic drones. A game condition is created by an incident and managed by a `GameConditionManager`.

## GameConditionDef

`GameConditionDef` extends `Def` and defines the metadata for a game condition type.

### Key Fields

| Field | Type | Description |
|---|---|---|
| `conditionClass` | `Type` | The C# class (must extend `GameCondition`) that implements the effect |
| `canBePermanent` | `bool` | Whether this condition can be set as permanent (infinite duration) |
| `preventRain` | `bool` | Blocks rain while active |
| `endMessage` | `string` | Message displayed when the condition expires |
| `colorizeWorldOverlay` | `bool` | Whether to tint the world map overlay |
| `worldOverlayColor` | `Color` | Color for world map overlay tinting |
| `weatherDef` | `WeatherDef` | Force specific weather while active |
| `temperatureOffset` | `float` | Static temperature modifier (for simple temp conditions) |
| `description` | `string` | Player-facing description |

### Built-in Game Conditions

| DefName | conditionClass | Description |
|---|---|---|
| `SolarFlare` | `GameCondition` | Disables electrical devices |
| `Eclipse` | `GameCondition_Eclipse` | Blocks sunlight, darkens the map |
| `PsychicDrone` | `GameCondition_PsychicEmanation` | Negative mood effect on colonists |
| `PsychicSoothe` | `GameCondition_PsychicEmanation` | Positive mood effect on colonists |
| `ToxicFallout` | `GameCondition_ToxicFallout` | Poisons unroofed creatures, kills plants |
| `VolcanicWinter` | `GameCondition_VolcanicWinter` | Reduces light, lowers temperature |
| `HeatWave` | `GameCondition_TemperatureOffset` | Increases ambient temperature |
| `ColdSnap` | `GameCondition_TemperatureOffset` | Decreases ambient temperature |
| `Flashstorm` | `GameCondition_Flashstorm` | Repeated lightning strikes in a localized area |
| `ClimateCycle` | `GameCondition_ClimateCycle` | Multi-year orbital temperature oscillation |
| `Planetkiller` | `GameCondition_Planetkiller` | Countdown to planet destruction |
| `Aurora` | `GameCondition_Aurora` | Beautiful sky display, mood boost |
| `ToxicSpewer` | `GameCondition_ToxicFallout` | Localized toxic fallout from a spewer |
| `WeatherController` | `GameCondition` | Forces specific weather (from a machine) |
| `EMIField` | `GameCondition` | Localized electronics disruption |

### XML Example

```xml
<GameConditionDef>
  <defName>Eclipse</defName>
  <label>eclipse</label>
  <description>An eclipse is shadowing the surface.
  It will be dark, even during the daytime.</description>
  <conditionClass>RimWorld.GameCondition_Eclipse</conditionClass>
  <canBePermanent>true</canBePermanent>
  <endMessage>The eclipse is ending. Sunlight returns to normal.</endMessage>
</GameConditionDef>

<GameConditionDef>
  <defName>ToxicFallout</defName>
  <label>toxic fallout</label>
  <description>A plume of toxic dust from some distant source is slowly
  settling over this entire region. Any living thing not under a roof will
  be slowly poisoned, and items left outside will corrode.</description>
  <conditionClass>RimWorld.GameCondition_ToxicFallout</conditionClass>
  <canBePermanent>true</canBePermanent>
  <preventRain>true</preventRain>
  <endMessage>The toxic fallout is clearing up.</endMessage>
</GameConditionDef>

<GameConditionDef>
  <defName>HeatWave</defName>
  <label>heat wave</label>
  <description>An extreme wave of heat is baking the area.</description>
  <conditionClass>RimWorld.GameCondition_TemperatureOffset</conditionClass>
  <canBePermanent>false</canBePermanent>
  <temperatureOffset>17</temperatureOffset>
  <endMessage>The heat wave is ending. Temperatures are returning
  to normal.</endMessage>
</GameConditionDef>

<GameConditionDef>
  <defName>ColdSnap</defName>
  <label>cold snap</label>
  <description>An unusual cold snap is freezing the region.</description>
  <conditionClass>RimWorld.GameCondition_TemperatureOffset</conditionClass>
  <canBePermanent>false</canBePermanent>
  <temperatureOffset>-20</temperatureOffset>
  <endMessage>The cold snap is ending. Temperatures are returning
  to normal.</endMessage>
</GameConditionDef>
```

---

## GameCondition (Base Class)

The `GameCondition` class is the runtime instance of an active condition. It provides lifecycle hooks and virtual methods that subclasses override to implement specific effects.

### Fields

| Field | Type | Description |
|---|---|---|
| `gameConditionManager` | `GameConditionManager` | The manager that owns this condition |
| `def` | `GameConditionDef` | The definition this instance was created from |
| `startTick` | `int` | Game tick when the condition began |
| `duration` | `int` | How long the condition lasts (-1 if permanent) |
| `permanent` | `bool` | Whether this condition persists indefinitely |

### Key Properties

| Property | Description |
|---|---|
| `Expired` | True when `TicksPassed >= duration` (and not permanent) |
| `TicksPassed` | Current game tick minus `startTick` |
| `TicksLeft` | `duration - TicksPassed` |
| `AffectedMaps` | List of maps this condition affects (hierarchy-aware) |
| `SingleMap` | Convenience accessor when condition affects exactly one map |
| `Label` / `LabelCap` | Display name |
| `TooltipString` | Rich text for UI tooltips (includes start date, elapsed time) |

### Virtual Methods (Override Points)

These are the methods you override in a custom `GameCondition` subclass:

```csharp
public class GameCondition : IExposable
{
    // === Lifecycle ===

    // Called once when the condition is first registered
    public virtual void Init() { }

    // Called once when the condition expires or is removed
    public virtual void End() { }

    // Called every game tick while active
    public virtual void GameConditionTick() { }

    // Called every render frame while active
    public virtual void GameConditionDraw(Map map) { }

    // === Environmental Modifiers ===

    // Temperature offset applied to affected maps
    public virtual float TemperatureOffset()
    {
        return def.temperatureOffset;
    }

    // Sky appearance blending factor (0 = no effect, 1 = full override)
    public virtual float SkyTargetLerpFactor(Map map)
    {
        return 0f;
    }

    // The sky target to blend toward
    public virtual SkyTarget? SkyTarget(Map map)
    {
        return null;
    }

    // === Density Modifiers ===

    // Multiplier on animal spawn density (0 = no animals)
    public virtual float AnimalDensityFactor(Map map)
    {
        return 1f;
    }

    // Multiplier on plant growth density (0 = no plants)
    public virtual float PlantDensityFactor(Map map)
    {
        return 1f;
    }

    // === Behavioral Effects ===

    // Whether pawns can enjoy being outside
    public virtual bool AllowEnjoyableOutsideNow(Map map)
    {
        return true;
    }

    // Chance factor for sky-gazing joy activity
    public virtual float SkyGazeChanceFactor(Map map)
    {
        return 1f;
    }

    // Per-cell effects (called for each outdoor cell)
    public virtual void DoCellSteadyEffects(IntVec3 c, Map map) { }

    // === Save/Load ===
    public virtual void ExposeData()
    {
        // Serialize startTick, duration, permanent, def
    }
}
```

---

## Built-in GameCondition Examples

### GameCondition_Eclipse

A simple visual-only condition that darkens the sky:

```csharp
public class GameCondition_Eclipse : GameCondition
{
    private const int LerpTicks = 200;

    private SkyColorSet EclipseSkyColors = new SkyColorSet(
        new Color(0.482f, 0.603f, 0.682f),   // sky
        Color.white,                            // shadow
        new Color(0.6f, 0.6f, 0.6f),           // overlay
        1f);                                    // saturation

    public override float SkyTargetLerpFactor(Map map)
    {
        return GameConditionUtility.LerpInOutValue(this, 200f, 1f);
    }

    public override SkyTarget? SkyTarget(Map map)
    {
        return new SkyTarget?(new SkyTarget(
            0f,                    // glow (darkness level)
            this.EclipseSkyColors,
            1f,                    // sun brightness
            0f));                  // night sky brightness
    }
}
```

### GameCondition_ToxicFallout

A complex condition with damage, plant death, and corpse decay:

```csharp
public class GameCondition_ToxicFallout : GameCondition
{
    private const int CheckInterval = 3451; // ~every 57 seconds

    public override void GameConditionTick()
    {
        // Apply toxic damage to outdoor pawns periodically
        foreach (Map map in AffectedMaps)
        {
            if (Find.TickManager.TicksGame % CheckInterval == 0)
            {
                DoPawnsToxicDamage(map);
            }
        }
    }

    private void DoPawnsToxicDamage(Map map)
    {
        foreach (Pawn pawn in map.mapPawns.AllPawnsSpawned)
        {
            if (!pawn.Position.Roofed(map) && pawn.RaceProps.IsFlesh)
            {
                // Apply toxic buildup based on sensitivity
                float severity = 0.028758334f
                    * pawn.GetStatValue(StatDefOf.ToxicSensitivity);
                // Randomize slightly per-pawn
                severity *= Rand.RangeSeeded(0.85f, 1.15f, pawn.thingIDNumber);
                HealthUtility.AdjustSeverity(pawn,
                    HediffDefOf.ToxicBuildup, severity);
            }
        }
    }

    // Kill plants and rot corpses in unroofed areas
    public override void DoCellSteadyEffects(IntVec3 c, Map map)
    {
        if (c.Roofed(map)) return;

        List<Thing> things = c.GetThingList(map);
        foreach (Thing thing in things)
        {
            if (thing is Plant && Rand.Value < 0.0065f)
            {
                thing.Kill(); // ~0.65% chance per tick
            }
            else if (thing.def.IsCorpse)
            {
                CompRottable comp = thing.TryGetComp<CompRottable>();
                if (comp != null && comp.Stage < RotStage.Dessicated)
                {
                    comp.RotProgress += 3000f; // Accelerate decay
                }
            }
        }
    }

    // Block all animal and plant spawning
    public override float AnimalDensityFactor(Map map) => 0f;
    public override float PlantDensityFactor(Map map) => 0f;
    public override bool AllowEnjoyableOutsideNow(Map map) => false;
}
```

### GameCondition_TemperatureOffset

Used by both HeatWave and ColdSnap -- the XML `temperatureOffset` field determines whether it heats or cools:

```csharp
public class GameCondition_TemperatureOffset : GameCondition
{
    private const int LerpTicks = 12000; // Gradual onset (~3.3 hours)

    public override float TemperatureOffset()
    {
        return GameConditionUtility.LerpInOutValue(
            this, (float)LerpTicks, def.temperatureOffset);
    }
}
```

---

## GameConditionManager

`GameConditionManager` is a sealed class that owns and manages all active game conditions for either a map or the world.

### Hierarchy

Game conditions exist at two levels:

```
World GameConditionManager (global conditions)
  |
  +-- Map GameConditionManager (per-map conditions)
       parent -> World manager
```

When querying conditions that affect a map, the system checks both the map-level manager and the world-level manager (via the `Parent` property).

### Key Methods

```csharp
public sealed class GameConditionManager : IExposable
{
    // Register a new condition and call Init()
    public void RegisterCondition(GameCondition cond);

    // Check if a specific condition type is active
    public bool ConditionIsActive(GameConditionDef def);

    // Get the active instance of a condition by def
    public GameCondition GetActiveCondition(GameConditionDef def);

    // Get by type (generic)
    public T GetActiveCondition<T>() where T : GameCondition;

    // Get ALL conditions affecting a map (includes parent world conditions)
    public void GetAllGameConditionsAffectingMap(
        Map map, List<GameCondition> list);

    // Aggregate temperature from all active conditions
    public float AggregateTemperatureOffset();

    // Aggregate density factors
    public float AggregateAnimalDensityFactor(Map map);
    public float AggregatePlantDensityFactor(Map map);
    public float AggregateSkyGazeChanceFactor(Map map);

    // Per-cell effects for all active conditions
    public void DoSteadyEffects(IntVec3 c, Map map);

    // Tick and expire conditions
    public void GameConditionManagerTick();

    // Render visual effects
    public void GameConditionManagerDraw(Map map);

    // UI rendering
    public void DoConditionsUI(Rect rect);
    public float TotalHeightAt(float width);
}
```

### Lifetime of a GameCondition

```
IncidentWorker fires
  -> GameConditionMaker.MakeCondition(def, duration)
  -> manager.RegisterCondition(condition)
      -> condition.Init()

Each tick:
  -> manager.GameConditionManagerTick()
      -> condition.GameConditionTick()
      -> If condition.Expired:
          -> condition.End()
          -> Remove from active list

Each frame:
  -> manager.GameConditionManagerDraw(map)
      -> condition.GameConditionDraw(map)
```

---

## Creating a Custom GameCondition

### Step 1: Define the C# Class

```csharp
using RimWorld;
using Verse;
using UnityEngine;

namespace MyMod
{
    public class GameCondition_AcidRain : GameCondition
    {
        private const int DamageInterval = 2500; // ~42 seconds
        private const int LerpTicks = 300;

        private SkyColorSet acidSkyColors = new SkyColorSet(
            new Color(0.4f, 0.55f, 0.2f),   // sickly green sky
            new Color(0.85f, 0.85f, 0.85f),  // shadow
            new Color(0.5f, 0.6f, 0.3f),     // overlay
            0.8f);                            // saturation

        public override void Init()
        {
            base.Init();
            // One-time setup when condition starts
        }

        public override void GameConditionTick()
        {
            base.GameConditionTick();

            foreach (Map map in AffectedMaps)
            {
                if (Find.TickManager.TicksGame % DamageInterval == 0)
                {
                    DamageOutdoorStructures(map);
                }
            }
        }

        private void DamageOutdoorStructures(Map map)
        {
            // Damage unroofed buildings
            foreach (Building building in map.listerBuildings.allBuildingsColonist)
            {
                if (!building.Position.Roofed(map) && Rand.Value < 0.02f)
                {
                    building.TakeDamage(new DamageInfo(
                        DamageDefOf.Deterioration, 2f));
                }
            }
        }

        public override float SkyTargetLerpFactor(Map map)
        {
            return GameConditionUtility.LerpInOutValue(this, LerpTicks, 1f);
        }

        public override SkyTarget? SkyTarget(Map map)
        {
            return new SkyTarget?(new SkyTarget(
                0.5f, acidSkyColors, 1f, 0f));
        }

        public override float PlantDensityFactor(Map map) => 0.5f;
        public override bool AllowEnjoyableOutsideNow(Map map) => false;

        public override void DoCellSteadyEffects(IntVec3 c, Map map)
        {
            if (c.Roofed(map)) return;

            // Slowly damage plants
            Plant plant = c.GetPlant(map);
            if (plant != null && Rand.Value < 0.003f)
            {
                plant.TakeDamage(new DamageInfo(
                    DamageDefOf.Deterioration, 1f));
            }
        }

        public override void End()
        {
            base.End();
            // Cleanup when condition expires
            Messages.Message(def.endMessage,
                MessageTypeDefOf.PositiveEvent);
        }
    }
}
```

### Step 2: Define the XML

```xml
<GameConditionDef>
  <defName>MyMod_AcidRain</defName>
  <label>acid rain</label>
  <description>Corrosive acid rain is falling across the region.
  Structures and living things left exposed will suffer damage.</description>
  <conditionClass>MyMod.GameCondition_AcidRain</conditionClass>
  <canBePermanent>false</canBePermanent>
  <preventRain>false</preventRain>
  <endMessage>The acid rain has stopped. The air is clearing.</endMessage>
</GameConditionDef>
```

### Step 3: Create the Incident to Trigger It

```xml
<IncidentDef>
  <defName>MyMod_AcidRainEvent</defName>
  <label>acid rain</label>
  <category>Misc</category>
  <targetTags>
    <li>Map_PlayerHome</li>
  </targetTags>
  <workerClass>RimWorld.IncidentWorker_MakeGameCondition</workerClass>
  <baseChance>1.5</baseChance>
  <gameCondition>MyMod_AcidRain</gameCondition>
  <durationDays>1.0~3.0</durationDays>
  <letterLabel>Acid Rain</letterLabel>
  <letterText>Corrosive rain is falling. Get everything under a roof!</letterText>
  <letterDef>ThreatSmall</letterDef>
</IncidentDef>
```

---

## GameConditionUtility

Helper class with commonly used methods:

```csharp
public static class GameConditionUtility
{
    // Smooth lerp in/out for a game condition
    // Ramps up over lerpTicks at start, ramps down over lerpTicks at end
    public static float LerpInOutValue(
        GameCondition gameCondition,
        float lerpTicks,
        float maxValue = 1f);

    // Variant using raw tick values
    public static float LerpInOutValue(
        float ticksPassed,
        float ticksLeft,
        float lerpTicks,
        float maxValue = 1f);
}
```

This is used extensively by visual conditions (Eclipse, Aurora) to smoothly fade effects in and out rather than appearing instantly.

---

## Accessing Active Conditions

### From Code

```csharp
// Check if a condition is active on a specific map
Map map = Find.CurrentMap;
bool isToxic = map.gameConditionManager
    .ConditionIsActive(GameConditionDefOf.ToxicFallout);

// Get the active instance
GameCondition_ToxicFallout toxicFallout =
    map.gameConditionManager
       .GetActiveCondition<GameCondition_ToxicFallout>();

// Check world-level conditions too
List<GameCondition> allConditions = new List<GameCondition>();
map.gameConditionManager
   .GetAllGameConditionsAffectingMap(map, allConditions);

// Manually start a game condition
GameCondition newCondition = GameConditionMaker.MakeCondition(
    GameConditionDefOf.Eclipse, durationTicks: 30000);
map.gameConditionManager.RegisterCondition(newCondition);
```

### Dev Mode

In developer mode, use the debug actions menu to start any game condition manually:
- Debug Actions > Start game condition
- Select the condition and optional duration.

---

## Permanent Conditions

Conditions can be set as permanent (infinite duration) when `canBePermanent` is true in the def:

```csharp
GameCondition condition = GameConditionMaker.MakeConditionPermanent(
    GameConditionDefOf.ClimateCycle);
map.gameConditionManager.RegisterCondition(condition);
```

Permanent conditions do not expire naturally and must be ended programmatically or via a scenario/quest ending them. Scenarios can define permanent starting conditions this way.

### Scenario Configuration

```xml
<ScenPart_StartingGameCondition>
  <def>GameCondition_ToxicFallout</def>
  <permanent>true</permanent>
</ScenPart_StartingGameCondition>
```
