# Determinism in RimWorld Multiplayer

> Reference document for understanding and maintaining determinism when building mods
> compatible with Zetrith's Multiplayer mod (rwmt/Multiplayer).

## Why Determinism Matters

In deterministic lockstep multiplayer, **all clients run the same simulation independently**. Only player inputs (commands) are transmitted over the network. This means:

> "Given the same inputs, every client must produce exactly the same outputs."

If any client's simulation state diverges from the others -- even by a single bit -- a **desync** occurs. The game detects this mismatch and notifies players, often requiring a rejoin or restart.

Every mod loaded in multiplayer must maintain determinism. A single non-deterministic operation in any mod can cause desyncs for all players.

## Interface vs. Simulation Separation

The most important concept for determinism is the strict separation between **interface** (UI/rendering) code and **simulation** (game logic) code.

```csharp
// From Multiplayer.cs
public static bool Ticking =>
    AsyncWorldTimeComp.tickingWorld ||
    AsyncTimeComp.tickingMap != null ||
    ConstantTicker.ticking;

public static bool InInterface =>
    Client != null
    && !Ticking
    && !ExecutingCmds
    && !reloading
    && Current.ProgramState == ProgramState.Playing
    && LongEventHandler.currentEvent == null;
```

**Rules:**
- **Simulation code** (ticking, command execution): Must be 100% deterministic. All clients execute identical code paths.
- **Interface code** (UI drawing, rendering): Can be non-deterministic. Each client renders independently. Must NOT modify game state directly.

The mod patches many vanilla methods to skip UI-only calculations during simulation, preventing them from affecting game state.

## What Breaks Determinism

### 1. Random Number Generation

RimWorld uses `Verse.Rand` for RNG. The Multiplayer mod carefully controls this:

**Problem:** If clients call `Rand.Value` a different number of times, their RNG sequences diverge permanently.

**How the mod handles it:**
- Fixed seeds ensure all clients generate identical random sequences
- `Rand.PushState()` / `Rand.PopState()` pattern preserves RNG state during non-deterministic operations
- RNG state is tracked per-map (`AsyncTimeComp.randState`) and globally
- RNG state is compared between clients for desync detection

**What breaks it in mods:**
```csharp
// BAD: Calling Rand during UI rendering
public override void DoWindowContents(Rect rect)
{
    float randomOffset = Rand.Range(0f, 10f);  // DESYNC!
    // This is called during UI, not during ticking,
    // but if it somehow affects game state, it's a problem
}

// BAD: Conditional random based on local state
public void Tick()
{
    if (DateTime.Now.Second % 2 == 0)  // Different on each machine!
        Rand.Value;  // Called different # of times
}

// GOOD: Deterministic random usage
public void Tick()
{
    float chance = Rand.Value;  // Same on all clients
    if (chance < 0.5f)
        DoSomething();
}
```

### 2. Dictionary Iteration Order

**Problem:** In .NET, `Dictionary<TKey, TValue>` does not guarantee iteration order. Different clients may iterate in different orders, causing different outcomes.

```csharp
// BAD: Dictionary iteration order is non-deterministic
Dictionary<Pawn, float> pawnScores = new();
foreach (var kvp in pawnScores)  // Order may differ!
{
    if (kvp.Value > threshold)
        SelectedPawn = kvp.Key;  // Different pawn on different clients
}

// GOOD: Sort before iterating
foreach (var kvp in pawnScores.OrderBy(p => p.Key.thingIDNumber))
{
    if (kvp.Value > threshold)
        SelectedPawn = kvp.Key;
}

// GOOD: Use a deterministic collection
SortedDictionary<int, Pawn> orderedPawns = new();
```

**Note:** `HashSet<T>` has the same problem. Use sorted alternatives or sort before iterating when order affects game state.

### 3. Static Mutable State

**Problem:** Static fields persist across the application. If a static field is modified differently on different clients (e.g., based on UI interactions or timing), it causes desyncs.

```csharp
// BAD: Static state modified non-deterministically
public static class MyModState
{
    public static int counter = 0;  // Shared across all instances

    public static void OnButtonClick()
    {
        counter++;  // Only incremented on the clicking client
    }

    public static void Tick()
    {
        if (counter > 10)  // Different on each client!
            DoSomething();
    }
}

// GOOD: Use instance state tied to game objects
public class MyComp : ThingComp
{
    public int counter = 0;  // Per-instance, saved with the game

    [SyncMethod]
    public void IncrementCounter()
    {
        counter++;  // Synced to all clients
    }
}
```

### 4. DateTime.Now and Environment.TickCount

**Problem:** `DateTime.Now`, `DateTime.UtcNow`, `Environment.TickCount`, and similar system time functions return different values on different machines.

```csharp
// BAD: System time in game logic
public void Tick()
{
    if (DateTime.Now.Hour > 12)  // Different per timezone!
        ActivateNightMode();
}

// BAD: Timing with real time
private long lastAction = Environment.TickCount;
public void Tick()
{
    if (Environment.TickCount - lastAction > 1000)  // Varies per machine!
        DoAction();
}

// GOOD: Use game ticks
public void Tick()
{
    if (Find.TickManager.TicksGame % 120 == 0)  // Same on all clients
        DoAction();
}
```

The Multiplayer mod patches `DateTime.Now` and related calls to return deterministic values during simulation, but mods should avoid relying on this.

### 5. Threading Issues

**Problem:** Background threads introduce race conditions and non-deterministic execution order. The main game simulation MUST run single-threaded.

```csharp
// BAD: Background thread modifying game state
Task.Run(() =>
{
    var result = ExpensiveCalculation();
    pawn.health.AddHediff(result);  // Race condition! Game thread issue!
});

// BAD: Async/await in game logic
public async void Tick()
{
    var data = await FetchFromAPI();  // Non-deterministic timing!
    ApplyData(data);  // Executes at different times on different clients
}

// GOOD: All game state changes on main thread during ticks
public void Tick()
{
    if (pendingResult != null)
    {
        ApplyData(pendingResult);  // Applied during tick, deterministic
        pendingResult = null;
    }
}
```

**For RimTalk specifically:** API calls to LLMs run on background threads, which is fine as long as:
- Results are queued and processed on the main thread
- The timing of when results arrive does NOT affect game state deterministically
- No game state is read from background threads
- All visible effects (bubbles, mood, social) happen through synced methods

### 6. Hash Code Non-Determinism

**Problem:** `object.GetHashCode()` can return different values on different .NET runtime instances, especially for reference types.

```csharp
// BAD: Using GetHashCode for deterministic decisions
public void Tick()
{
    int hash = myObject.GetHashCode();
    if (hash % 2 == 0)  // Different on different clients!
        DoSomething();
}

// BAD: HashSet/Dictionary relying on default hash for ordering
var set = new HashSet<MyObject>();  // Iteration order varies

// GOOD: Use deterministic identifiers
public void Tick()
{
    int id = pawn.thingIDNumber;  // Deterministic
    if (id % 2 == 0)
        DoSomething();
}
```

### 7. Floating Point Considerations

**Problem:** Floating-point arithmetic can produce different results on different CPU architectures, especially with extended precision (x87 FPU vs SSE).

```csharp
// POTENTIALLY PROBLEMATIC: Complex floating point chains
float result = a * b + c * d;  // May differ across CPUs

// The mod tracks floating-point rounding mode
public enum RoundModeEnum { ... }
// ClientSyncOpinion checks: if (roundMode != other.roundMode)
//     return "FP round mode doesn't match";
```

The Multiplayer mod monitors floating-point rounding modes via `RoundMode.GetCurrentRoundMode()` and includes this in desync checks. While modern x86-64 CPUs generally produce consistent results, the mod still validates this.

**Mitigation in mods:**
- Avoid long chains of floating-point operations where tiny differences could compound
- Use integer arithmetic where possible for critical game logic
- Be aware that `Math.Round`, `Math.Floor`, `Math.Ceiling` near boundary values can differ

### 8. Collection Ordering in LINQ

**Problem:** LINQ operations like `First()`, `Where().First()`, or `Select()` on unordered collections can return different elements on different clients.

```csharp
// BAD: First() on unordered source
var target = allPawns.Where(p => p.health.Downed).First();

// GOOD: OrderBy with deterministic key first
var target = allPawns
    .Where(p => p.health.Downed)
    .OrderBy(p => p.thingIDNumber)
    .First();
```

### 9. String Comparisons with Culture

**Problem:** Culture-dependent string comparisons can differ by locale.

```csharp
// BAD: Culture-dependent comparison
list.Sort((a, b) => a.label.CompareTo(b.label));

// GOOD: Ordinal comparison
list.Sort((a, b) => string.Compare(a.label, b.label,
    StringComparison.Ordinal));
```

### 10. Reflection and Type Ordering

**Problem:** `Assembly.GetTypes()`, `Type.GetMembers()` etc. don't guarantee order.

```csharp
// BAD: Iterating types without sorting
foreach (var type in assembly.GetTypes())
    RegisterHandler(type);  // Order may differ

// GOOD: Sort first
foreach (var type in assembly.GetTypes().OrderBy(t => t.FullName))
    RegisterHandler(type);
```

## Desync Detection System

### How Detection Works

The mod continuously monitors game state across clients using `SyncCoordinator`:

```csharp
public class SyncCoordinator
{
    public readonly List<ClientSyncOpinion> knownClientOpinions = [];
    private ClientSyncOpinion currentOpinion;
    public int lastValidTick = -1;

    public void AddClientOpinionAndCheckDesync(ClientSyncOpinion newOpinion)
    {
        // Compare opinions from different clients
        var desyncMessage = oldOpinion.CheckForDesync(newOpinion);

        if (desyncMessage != null)
        {
            Multiplayer.session.desynced = true;
            TickPatch.ClearSimulating();
            OnMainThread.Enqueue(() => HandleDesync(...));
        }
    }
}
```

### ClientSyncOpinion

Each client periodically generates a `ClientSyncOpinion` containing:

```csharp
public class ClientSyncOpinion
{
    public int startTick;
    public List<uint> commandRandomStates;    // RNG after commands
    public List<uint> worldRandomStates;      // RNG after world ticks
    public List<MapRandomStateData> mapStates; // RNG per map
    public List<int> desyncStackTraceHashes;  // Execution trace hashes
    public RoundModeEnum roundMode;           // FP rounding mode
}
```

### What Is Compared

```csharp
public string CheckForDesync(ClientSyncOpinion other)
{
    // 1. Floating-point rounding mode
    if (roundMode != other.roundMode)
        return "FP round mode doesn't match";

    // 2. Map instances match
    if (!mapStates.Select(m => m.mapId)
        .SequenceEqual(other.mapStates.Select(m => m.mapId)))
        return "Map instances don't match";

    // 3. Per-map random states
    foreach (var (map1, map2) in joined)
        if (!map1.randomStates.SequenceEqual(map2.randomStates))
            return $"Wrong random state on map {map1.mapId}";

    // 4. World random state
    if (!worldRandomStates.SequenceEqual(other.worldRandomStates))
        return "Wrong random state for the world";

    // 5. Command random states
    if (!commandRandomStates.SequenceEqual(other.commandRandomStates))
        return "Random state from commands doesn't match";

    // 6. Execution trace hashes
    if (!desyncStackTraceHashes.SequenceEqual(other.desyncStackTraceHashes))
        return "Trace hashes don't match";

    return null;  // No desync
}
```

### Desync Debugging

When a desync is detected, the mod generates detailed reports including:

| Component | File | Purpose |
|-----------|------|---------|
| `SaveableDesyncInfo` | `SaveableDesyncInfo.cs` | Gathers comprehensive debug info |
| `LogGenerator` | `LogGenerator.cs` | Creates human-readable desync logs |
| `MetadataGenerator` | `MetadataGenerator.cs` | System and version metadata |
| `UserReadableDesyncInfo` | `UserReadableDesyncInfo.cs` | User-facing desync report |
| `DeferredStackTracing` | `DeferredStackTracing.cs` | Stack trace collection |
| `JittedMethods` | `JittedMethods.cs` | JIT-compiled method tracking |

**Desync report contents:**
- Tick where divergence occurred
- RimWorld and mod versions
- System information
- Execution traces from local and remote clients
- Random number states at point of divergence
- Stack traces leading to the desync

Reports are saved to `MpDesyncs/` folder under the save data directory.

### Stack Trace Logging

The mod can collect stack traces during simulation to identify exactly where execution diverges:

```csharp
public class StackTraceLogItem
{
    // Hash of the stack trace (compared across clients)
    public int hash;
    // Full trace (collected after desync for debugging)
    public string trace;
}
```

During normal gameplay, only hashes are compared (for performance). After a desync is detected, full stack traces are collected for the report.

## Common Desync Causes in Mods

### Cause 1: Unsynced UI Actions

```csharp
// DESYNC: Button directly modifies game state
yield return new Command_Action
{
    action = () => building.SetForbidden(false)  // Only on clicking client!
};

// FIX: Use [SyncMethod]
[SyncMethod]
public void Unforbid() => building.SetForbidden(false);

yield return new Command_Action
{
    action = Unforbid  // Now synced to all clients
};
```

### Cause 2: Mod Settings Affecting Simulation

```csharp
// DESYNC: Each player may have different settings
public void Tick()
{
    if (MyModSettings.enableFeature)  // Different per player!
        DoFeature();
}

// FIX: Settings that affect simulation must be synced
// Use MP.RegisterSyncField or game-state-stored settings
```

### Cause 3: External Data Sources

```csharp
// DESYNC: Reading from files or network
public void Tick()
{
    var data = File.ReadAllText("config.json");  // Different per machine!
    ApplyConfig(data);
}
```

### Cause 4: System.Random Instead of Verse.Rand

```csharp
// DESYNC: System.Random is not controlled by the MP mod
var rng = new System.Random();
int value = rng.Next();  // Different on each client!

// FIX: Use Verse.Rand
int value = Rand.Range(0, 100);  // Controlled by MP mod
```

### Cause 5: Parallel/Async Operations Modifying State

```csharp
// DESYNC: Parallel operations with non-deterministic ordering
Parallel.ForEach(pawns, pawn =>
{
    pawn.needs.mood.thoughts.memories.TryGainMemory(thought);
});

// FIX: Sequential deterministic processing
foreach (var pawn in pawns.OrderBy(p => p.thingIDNumber))
{
    pawn.needs.mood.thoughts.memories.TryGainMemory(thought);
}
```

## Determinism Checklist for Mod Developers

When reviewing your mod for multiplayer compatibility:

- [ ] No `DateTime.Now`, `DateTime.UtcNow`, `Environment.TickCount` in simulation code
- [ ] No `System.Random` -- use `Verse.Rand` only
- [ ] No `Dictionary` or `HashSet` iteration where order matters
- [ ] No `GetHashCode()` for deterministic decisions
- [ ] No background threads or `Task.Run()` that modify game state
- [ ] No `async/await` in tick methods
- [ ] No file I/O during simulation
- [ ] No network requests during simulation
- [ ] All UI actions that change game state go through `[SyncMethod]`
- [ ] All user-changeable fields use `[SyncField]` or equivalent
- [ ] Static mutable state is either avoided or synchronized
- [ ] LINQ operations on unordered collections include `OrderBy` with deterministic key
- [ ] String comparisons use ordinal (not culture-dependent) where order matters
- [ ] Mod settings that affect simulation are synced across clients

## Sources

- [Determinism and Desyncs (DeepWiki)](https://deepwiki.com/rwmt/Multiplayer/7-determinism-and-desyncs)
- [rwmt/Multiplayer Source: Desyncs/](https://github.com/rwmt/Multiplayer/tree/master/Source/Client/Desyncs)
- [HackMD FAQ - Common Desync Reasons](https://hackmd.io/@rimworldmultiplayer/faq)
- [rwmt/Multiplayer Source: AsyncTime/](https://github.com/rwmt/Multiplayer/tree/master/Source/Client/AsyncTime)
