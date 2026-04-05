# RimWorld Tick System

## Overview

The tick system is RimWorld's simulation heartbeat. Every game action -- pawn movement, plant growth, weather changes, combat -- is driven by discrete simulation steps called "ticks." The `TickManager` class orchestrates this system, determining how many ticks to execute per Unity frame based on the current game speed.

## TickManager Class

`TickManager` is the central class managing game timing. It is owned by the `Game` instance and accessed via `Find.TickManager`.

### Key Fields

```csharp
public sealed class TickManager : IExposeData
{
    // Core tick counter
    private int ticksGameInt;          // Ticks since game start
    private int gameStartAbsTick;      // Absolute tick at game start (calendar offset)
    private float realTimeToTickThrough; // Fractional tick accumulator

    // Speed control
    private TimeSpeed curTimeSpeed = TimeSpeed.Normal;
    private TimeSpeed prePauseTimeSpeed;

    // Calendar
    private int startingYearInt = 5500;  // Default RimWorld start year

    // Tick lists (registered Things)
    private TickList tickListNormal;    // Ticked every tick
    private TickList tickListRare;      // Ticked every 250 ticks
    private TickList tickListLong;      // Ticked every 2000 ticks

    // Performance
    private TimeSlower slower;
    private Stopwatch clock;
    private float WorstAllowedFPS = 22f;

    // State caching
    private int lastNothingHappeningCheckTick = -1;
    private bool nothingHappeningCached;
}
```

### Key Properties

```csharp
// Total ticks elapsed since this game started
int TicksGame { get; }

// Absolute ticks (includes calendar offset from year 5500)
int TicksAbs { get; }

// Starting year (default 5500)
int StartingYear { get; }

// Current game speed setting
TimeSpeed CurTimeSpeed { get; set; }

// Whether the game is paused
bool Paused { get; }

// Whether we are not in active play
bool NotPlaying { get; }

// Speed multiplier for current TimeSpeed
float TickRateMultiplier { get; }

// Real-time duration of one tick at current speed
float CurTimePerTick { get; }
```

## TimeSpeed Enum and Tick Rate Multipliers

The `TimeSpeed` enum defines the available game speeds:

```csharp
public enum TimeSpeed : byte
{
    Paused    = 0,
    Normal    = 1,
    Fast      = 2,
    Superfast = 3,
    Ultrafast = 4   // Dev mode only
}
```

### TickRateMultiplier Values

The `TickRateMultiplier` property returns how many ticks should execute per real-time second divided by the base rate:

| TimeSpeed | Multiplier | Ticks/Second | Notes |
|-----------|-----------|-------------|-------|
| `Paused` | 0 | 0 | No simulation |
| `Normal` | 1 | 60 | Base rate |
| `Fast` | 3 | 180 | ~3x normal |
| `Superfast` | 6 | 360 | ~6x normal |
| `Superfast` (nothing happening) | 12 | 720 | Auto-accelerated when idle |
| `Superfast` (no maps) | 120 | 7200 | Caravan-only acceleration |
| `Ultrafast` | 15 | 900 | Dev mode only |
| `Ultrafast` (no maps) | 150 | 9000 | Dev mode, caravan-only |

The "nothing happening" check (`NothingHappeningInGame()`) automatically doubles Superfast speed when all player pawns are asleep or the colony is idle. The "no maps" condition applies when all maps are abandoned (caravan-only play).

### CurTimePerTick

```csharp
// Inverse of effective tick rate
float CurTimePerTick => 1f / (60f * TickRateMultiplier);
```

## Tick Intervals

RimWorld defines three standard tick intervals for different update frequencies:

### Normal Tick (Every Tick)

- **Interval**: 1 tick (every simulation step)
- **Frequency at 1x speed**: 60 times per second
- **Use**: Movement, combat, active processes, animations
- **Callback**: `Thing.Tick()`, `ThingComp.CompTick()`
- **Set via XML**: `<tickerType>Normal</tickerType>`

### Rare Tick (Every 250 Ticks)

- **Interval**: 250 ticks (~4.17 seconds at 1x speed)
- **Frequency at 1x speed**: ~0.24 times per second
- **Use**: Needs updates, health checks, periodic state evaluation
- **Callback**: `Thing.TickRare()`, `ThingComp.CompTickRare()`
- **Set via XML**: `<tickerType>Rare</tickerType>`

### Long Tick (Every 2000 Ticks)

- **Interval**: 2000 ticks (~33.33 seconds at 1x speed)
- **Frequency at 1x speed**: ~0.03 times per second
- **Use**: Slow processes like plant growth, weather evaluation, story checks
- **Callback**: `Thing.TickLong()`, `ThingComp.CompTickLong()`
- **Set via XML**: `<tickerType>Long</tickerType>`

### Never

- **Interval**: N/A
- **Use**: Static objects that never need updating (walls, floors, inert items)
- **Set via XML**: `<tickerType>Never</tickerType>` (default)

### TickerType Enum

```csharp
public enum TickerType
{
    Never,     // Default -- no ticking
    Normal,    // Every tick
    Rare,      // Every 250 ticks
    Long       // Every 2000 ticks
}
```

## Game Time Mapping

RimWorld uses a fixed conversion between ticks and in-game time:

### Time Constants

| Unit | Ticks | Real Time (at 1x) |
|------|-------|--------------------|
| 1 game second | ~1.667 ticks | ~0.028 real seconds |
| 1 game minute | 100 ticks | ~1.667 real seconds |
| 1 game hour | 2,500 ticks | ~41.67 real seconds |
| 1 game day | 60,000 ticks | ~16.67 real minutes |
| 1 game quadrum (season) | 900,000 ticks | ~4.17 real hours |
| 1 game year | 3,600,000 ticks | ~16.67 real hours |

### GenDate Constants

```csharp
public static class GenDate
{
    public const int TicksPerDay = 60000;
    public const int HoursPerDay = 24;
    public const int DaysPerQuadrum = 15;
    public const int DaysPerYear = 60;        // 4 quadrums x 15 days
    public const int DaysPerTwelfth = 5;
    public const int TicksPerHour = 2500;
    public const int TicksPerQuadrum = 900000;
    public const int TicksPerYear = 3600000;
    public const float DaysPerMonth = 5f;
    public const float TicksPerRealSecond = 60f;

    // Quadrums (seasons)
    // Aprimay, Jugust, Septober, Decembary
    // Spring,  Summer, Fall,     Winter    (in temperate biomes)
}
```

### Calendar System

RimWorld's calendar differs from Earth's:

- **Year**: 60 days (4 quadrums of 15 days each)
- **Quadrum**: Equivalent to a season, 15 days
- **Day**: 24 hours (same as Earth)
- **Hour**: 2,500 ticks
- **Months/Twelfths**: Used internally, each 5 days

The game starts in year 5500 by default (configurable in scenario).

### Time Calculations

```csharp
// Current game hour (0-23)
int hour = GenLocalDate.HourOfDay(map);

// Current day of quadrum (0-14)
int day = GenLocalDate.DayOfQuadrum(map);

// Current quadrum
Quadrum quadrum = GenLocalDate.Quadrum(map);

// Current year
int year = GenLocalDate.Year(map);

// Convert ticks to days
float days = ticks / 60000f;

// Convert real seconds to ticks
int ticks = (int)(realSeconds * 60f);
```

## Frame vs Tick Distinction

This is a critical concept for mod developers:

### Frame (Unity Update)

- One call to `Root_Play.Update()`
- Rate determined by hardware (typically 60 FPS)
- Handles rendering, input, UI
- Multiple ticks may execute within a single frame

### Tick (Simulation Step)

- One call to `TickManager.DoSingleTick()`
- Rate determined by `TimeSpeed` setting
- Drives all game simulation
- At higher speeds, multiple ticks run per frame

### Ticks Per Frame

The number of ticks per frame varies:

```
At 1x speed:  60 ticks/sec / 60 FPS = ~1 tick per frame
At 3x speed:  180 ticks/sec / 60 FPS = ~3 ticks per frame
At 6x speed:  360 ticks/sec / 60 FPS = ~6 ticks per frame
At 15x speed: 900 ticks/sec / 60 FPS = ~15 ticks per frame
```

When the FPS drops below `WorstAllowedFPS` (22), the game reduces ticks per frame to maintain minimum visual responsiveness.

## TickManagerUpdate Method

Called every frame from `Game.UpdatePlay()`:

```
TickManagerUpdate()
  1. If paused or not playing → return
  2. Calculate realTimeToTickThrough += Time.deltaTime  (Unity frame time)
  3. Multiply by TickRateMultiplier * 60f → desired ticks
  4. Clamp to WorstAllowedFPS threshold
  5. For each tick needed this frame:
       → DoSingleTick()
  6. Update Stopwatch for performance tracking
```

### DoSingleTick Method

Executes one complete simulation step:

```
DoSingleTick()
  1. ticksGameInt++
  2. Check auto-screenshot interval
  3. Tick storyteller (Storyteller.StorytellerTick)
  4. Tick world (World.WorldTick)
  5. For each active map:
       a. Map.MapPreTick()
       b. tickListNormal.Tick()   (all Normal-interval Things)
       c. tickListRare.Tick()     (if ticksGame % 250 == 0)
       d. tickListLong.Tick()     (if ticksGame % 2000 == 0)
       e. Map.MapPostTick()
  6. Tick history
  7. Tick game components
  8. Tick letters, tales, battle log
  9. Tick quest manager
  10. Signal listeners (post-tick)
```

## TickList System

Things register with one of the three `TickList` instances based on their `tickerType`:

```csharp
// Registration (automatic when Thing spawns)
TickManager.RegisterAllTickabilityFor(Thing t);

// Which list based on def
TickList TickListFor(Thing t)
{
    switch (t.def.tickerType)
    {
        case TickerType.Normal: return tickListNormal;
        case TickerType.Rare:   return tickListRare;
        case TickerType.Long:   return tickListLong;
        default: return null; // Never -- not registered
    }
}

// Deregistration (automatic when Thing despawns)
TickManager.DeRegisterAllTickabilityFor(Thing t);
```

## Component Ticking

### GameComponent

Ticked every tick as part of `DoSingleTick()`:

```csharp
public abstract class GameComponent : IExposable
{
    public Game game;

    public GameComponent(Game game) { this.game = game; }

    public virtual void GameComponentTick() { }
    public virtual void GameComponentUpdate() { }     // Per-frame
    public virtual void GameComponentOnGUI() { }       // Per-GUI event
    public virtual void StartedNewGame() { }
    public virtual void LoadedGame() { }
    public virtual void FinalizeInit() { }
    public virtual void ExposeData() { }
}
```

### MapComponent

Ticked every tick via `Map.MapPostTick()`:

```csharp
public class MapComponent : IExposable
{
    public Map map;

    public MapComponent(Map map) { this.map = map; }

    public virtual void MapComponentTick() { }
    public virtual void MapComponentUpdate() { }       // Per-frame
    public virtual void MapComponentOnGUI() { }
    public virtual void MapGenerated() { }
    public virtual void FinalizeInit() { }
    public virtual void ExposeData() { }
}
```

### WorldComponent

Ticked every tick via `World.WorldTick()`:

```csharp
public class WorldComponent : IExposable
{
    public World world;

    public WorldComponent(World world) { this.world = world; }

    public virtual void WorldComponentTick() { }
    public virtual void WorldComponentUpdate() { }     // Per-frame
    public virtual void WorldComponentOnGUI() { }
    public virtual void FinalizeInit() { }
    public virtual void ExposeData() { }
}
```

### Automatic Registration

RimWorld automatically discovers and instantiates all subclasses of `GameComponent`, `MapComponent`, and `WorldComponent` via reflection. No XML registration is needed -- simply define the class and it will be created.

## HashOffset for Tick Distribution

To prevent performance spikes when many Things of the same type all tick simultaneously, RimWorld uses `HashOffset()`:

```csharp
// In a Thing's Tick() override:
public override void Tick()
{
    // Run expensive logic every 60 ticks (~1 second)
    // HashOffset distributes across frames
    if ((Find.TickManager.TicksGame + thingIDNumber.HashOffset()) % 60 == 0)
    {
        DoExpensiveWork();
    }
}
```

`thingIDNumber` is unique per Thing instance, so `HashOffset()` produces a different offset for each, spreading the workload across multiple ticks rather than all executing on the same tick.

### Common Intervals

```csharp
// Every ~1 second
(Find.TickManager.TicksGame + hash) % 60 == 0

// Every ~2.5 seconds
(Find.TickManager.TicksGame + hash) % 150 == 0

// Every ~5 seconds (close to rare tick)
(Find.TickManager.TicksGame + hash) % 300 == 0

// Every ~10 seconds
(Find.TickManager.TicksGame + hash) % 600 == 0

// Every ~1 minute
(Find.TickManager.TicksGame + hash) % 3600 == 0
```

## Variable Tick Rates (RimWorld 1.6+)

RimWorld 1.6 introduced variable tick rates that adjust pawn update frequency based on camera distance:

- Pawns far from the camera tick less frequently for non-critical systems
- Affected systems: needs, health recovery, mental state checks
- Critical systems (combat, movement) remain at full rate
- Improves performance on maps with many pawns

## TimeSlower

The `TimeSlower` class temporarily forces the game to Normal speed when important events occur:

```csharp
// Used internally when, e.g., a raid starts
Find.TickManager.slower.SignalForceNormalSpeed();

// Prevents players from missing critical events
// Reverts to previous speed after a short duration
```

## Practical Examples for Mod Development

### Harmony Patching TickManager

```csharp
// Patch DoSingleTick to inject custom logic each tick
[HarmonyPatch(typeof(TickManager), nameof(TickManager.DoSingleTick))]
public static class TickManagerPatch
{
    public static void Postfix()
    {
        // Runs after every tick
        if (Find.TickManager.TicksGame % 250 == 0)
        {
            // Custom rare-tick logic
        }
    }
}
```

### Custom GameComponent with Ticking

```csharp
public class MyGameComponent : GameComponent
{
    private int lastProcessedTick;

    public MyGameComponent(Game game) : base(game) { }

    public override void GameComponentTick()
    {
        // Runs every tick -- keep lightweight
        if (Find.TickManager.TicksGame % 500 == 0)
        {
            ProcessPeriodically();
        }
    }

    public override void ExposeData()
    {
        Scribe_Values.Look(ref lastProcessedTick, "lastProcessedTick");
    }
}
```

### Checking Game Time

```csharp
// Is it daytime? (hours 6-17)
bool isDaytime = GenLocalDate.HourOfDay(map) >= 6
              && GenLocalDate.HourOfDay(map) < 18;

// How many in-game days have passed?
float daysPassed = Find.TickManager.TicksGame / 60000f;

// Schedule something for 2 game hours from now
int futureTickAbs = Find.TickManager.TicksAbs + (2 * 2500);
```
