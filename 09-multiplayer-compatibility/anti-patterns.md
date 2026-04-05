# Multiplayer Anti-Patterns: Things That WILL Cause Desyncs

This document catalogs code patterns that are guaranteed or highly likely to cause desync errors in RimWorld Multiplayer. Each anti-pattern includes an explanation of why it breaks, what the desync looks like, and the correct alternative.

---

## 1. Using System.Random Instead of Verse.Rand

### The Problem

`System.Random` maintains its own independent state per instance. In multiplayer, each client has its own `System.Random` instances that may be seeded differently or consumed at different rates. The Multiplayer mod controls `Verse.Rand` to ensure all clients produce identical sequences, but it cannot intercept `System.Random`.

### Desync Signature

Random-related desyncs appear as divergent `RandState` values in desync traces. The stack trace will point to wherever the divergent random consumption occurred.

### Example (WRONG)

```csharp
private static readonly Random Random = new();

public static Pawn SelectRandomPawn(List<Pawn> pawns)
{
    int index = Random.Next(pawns.Count);  // DESYNC!
    return pawns[index];
}
```

### Correct Alternative

```csharp
public static Pawn SelectRandomPawn(List<Pawn> pawns)
{
    // Use Verse.Rand which is controlled by MP mod
    return pawns.RandomElement();
}
```

### Exception: Host-Only Code

If code is guaranteed to run only on the host (guarded by `if (IsClient) return;`), `System.Random` is acceptable because the result will be relayed via a `[SyncMethod]` rather than consumed by simulation directly.

RimTalk uses `System.Random` in `Cache.GetRandomWeightedPawn()`, but this is safe because pawn selection only runs on the host, and the selected pawn's talk results are synced via `SyncApplyInteraction`.

---

## 2. Dictionary Iteration in Game Logic

### The Problem

`Dictionary<K,V>` and `ConcurrentDictionary<K,V>` do not guarantee iteration order. The order depends on internal hash table layout, which can differ between:
- Different .NET runtime versions
- Different memory allocation patterns
- Different insertion/deletion histories

If tick-level code iterates a dictionary and the order affects which code path is taken (e.g., "process the first pawn found"), clients will diverge.

### Desync Signature

Difficult to diagnose. The desync trace shows identical code paths but different outcomes. Often manifests as one client applying an effect to PawnA while another applies it to PawnB.

### Example (WRONG)

```csharp
// ConcurrentDictionary iteration order is UNDEFINED
foreach (Pawn pawn in PawnCache.Keys)
{
    if (pawnState.HasResponses())
    {
        DisplayTalk(pawn);
        break;  // Which pawn is "first"? Different per client!
    }
}
```

### Correct Alternative

```csharp
// Sort by a stable, deterministic key
foreach (Pawn pawn in PawnCache.Keys.OrderBy(p => p.thingIDNumber))
{
    if (pawnState.HasResponses())
    {
        DisplayTalk(pawn);
        break;  // Same pawn on every client
    }
}
```

### Additional Dangerous Collections

- `HashSet<T>` -- unordered
- `ConcurrentBag<T>` -- unordered
- Any `IEnumerable<T>` from LINQ `GroupBy` without explicit ordering

---

## 3. Static Mutable State Accessed During Ticks

### The Problem

Static variables persist across the entire application lifetime. If a static variable is written from UI code (local to one client) and read during tick processing (must be identical on all clients), the values will differ.

### Desync Signature

State-dependent desyncs. The trace shows different branch outcomes because a static flag has different values on different clients.

### Example (WRONG)

```csharp
public static class MyMod
{
    // Set by the settings UI -- different per client!
    public static bool FeatureEnabled = true;

    // Called during DoSingleTick
    public static void Tick()
    {
        if (FeatureEnabled)  // DESYNC if clients have different settings
        {
            DoFeature();
        }
    }
}
```

### Correct Alternatives

1. **Use hardcoded MP defaults** for simulation code:
```csharp
public static void Tick()
{
    bool enabled = MP.IsInMultiplayer ? true : Settings.FeatureEnabled;
    if (enabled) DoFeature();
}
```

2. **Sync settings via SyncMethod** when changed.

3. **Restrict to host-only** if the feature drives non-deterministic work.

---

## 4. Async Operations During Game Simulation

### The Problem

`Task.Run()`, `async/await`, `ThreadPool.QueueUserWorkItem`, and similar async patterns produce results at unpredictable times. If the result is injected directly into game state from a callback, different clients will receive it at different ticks.

### Desync Signature

Sporadic desyncs that seem random. One client has a value that another does not yet have, or has it at a different tick.

### Example (WRONG)

```csharp
// Called during tick processing
public static void OnTick()
{
    Task.Run(async () =>
    {
        var result = await FetchFromAPI();
        // DESYNC! This runs at unpredictable time on each client
        pawn.health.AddHediff(HediffDefOf.MyEffect);
    });
}
```

### Correct Alternative

```csharp
private static readonly ConcurrentQueue<PendingResult> Pending = new();

// Tick processing (deterministic, all clients)
public static void OnTick()
{
    // Only host initiates async work
    if (!IsHost) return;
    Task.Run(async () =>
    {
        var result = await FetchFromAPI();
        Pending.Enqueue(result);  // Queue, don't apply
    });
}

// Frame update (non-deterministic, host only)
public void Update()
{
    if (!IsHost) return;
    if (Pending.TryDequeue(out var result))
    {
        SyncApplyResult(result.Data);  // Relay via sync
    }
}

[SyncMethod]
public static void SyncApplyResult(string data)
{
    // Runs on ALL clients at same tick
    // ... modify game state
}
```

---

## 5. DateTime.Now in Deterministic Code

### The Problem

`DateTime.Now`, `DateTime.UtcNow`, `Environment.TickCount`, and `Stopwatch` return values that differ between clients because each client has its own system clock and performance characteristics.

### Desync Signature

Time-based desyncs. Often appears as different elapsed time calculations leading to different branch outcomes.

### Example (WRONG)

```csharp
// During tick processing
public static void CheckTimeout()
{
    if ((DateTime.Now - _lastAction).TotalSeconds > 5.0)
    {
        // DESYNC! DateTime.Now differs between clients
        DoTimeoutAction();
    }
}
```

### Correct Alternatives

Use game ticks for time measurement in simulation code:

```csharp
public static void CheckTimeout()
{
    int currentTick = GenTicks.TicksGame;
    int intervalTicks = CommonUtil.GetTicksForDuration(5.0);  // 5 seconds in ticks
    if (currentTick - _lastActionTick >= intervalTicks)
    {
        DoTimeoutAction();
    }
}
```

`DateTime.Now` is acceptable in:
- UI code (display only, no game state effect)
- Host-only code (API logging, debug output)
- Timestamp storage that is never compared across clients

---

## 6. Non-Deterministic LINQ Operations

### The Problem

Certain LINQ methods do not guarantee deterministic ordering or evaluation:

- `AsParallel()` -- parallel execution with non-deterministic order
- `Distinct()` without a comparer on reference types -- hash-dependent
- `GroupBy()` -- group ordering is implementation-dependent
- `Aggregate()` on unordered sources

### Desync Signature

Subtle ordering desyncs. Output appears "random" and differs between clients.

### Example (WRONG)

```csharp
// During tick processing
var groups = pawns.AsParallel()  // DESYNC! Parallel = non-deterministic
    .GroupBy(p => p.Faction)
    .Select(g => g.First());
```

### Correct Alternative

```csharp
var groups = pawns
    .OrderBy(p => p.thingIDNumber)  // Deterministic order first
    .GroupBy(p => p.Faction)
    .Select(g => g.OrderBy(p => p.thingIDNumber).First());
```

Never use `AsParallel()` in code that runs during ticks.

---

## 7. Accessing UI State from Game Logic

### The Problem

UI state is local to each client. Examples of UI state that differs between clients:

- `Find.Selector.SelectedPawns` -- each player selects different things
- `Find.CurrentMap` -- players may be viewing different maps
- `WorldRendererUtility.CurrentWorldRenderMode` -- local rendering state
- `Event.current` -- Unity input events
- `Input.mousePosition` -- local mouse position
- `Verse.UI.screenWidth/screenHeight` -- local screen resolution

### Desync Signature

Branch-dependent desyncs. The trace shows one client took path A because `Find.CurrentMap` was Map1, while another took path B because it was Map2.

### Example (WRONG)

```csharp
// During tick processing
public bool CanTalk()
{
    // DESYNC! Find.CurrentMap is UI state
    if (Find.CurrentMap == null || Pawn.Map != Find.CurrentMap)
        return false;
    return true;
}
```

### Correct Alternative

```csharp
public bool CanTalk()
{
#if MULTIPLAYER
    if (MultiplayerBridge.IsMultiplayer)
    {
        // Only check deterministic properties
        return Pawn.Spawned && !Pawn.Dead;
    }
#endif
    // Singleplayer: UI checks are fine
    if (Find.CurrentMap == null || Pawn.Map != Find.CurrentMap)
        return false;
    return true;
}
```

---

## 8. File I/O During Ticks

### The Problem

File system operations during tick processing are dangerous because:
1. File access timing is non-deterministic
2. File contents may differ between clients
3. File operations can throw platform-specific exceptions
4. File locking behavior differs between operating systems

### Desync Signature

Usually manifests as exceptions on some clients but not others, or different data loaded from files.

### Example (WRONG)

```csharp
// During tick processing
public static void LoadConfig()
{
    // DESYNC! File may exist on one client but not another
    string data = File.ReadAllText("config.json");
    ApplyConfig(JsonConvert.DeserializeObject<Config>(data));
}
```

### Correct Alternative

- Load files during mod initialization (before ticks start)
- Use RimWorld's Scribe system for save/load (which the MP mod handles)
- If file data must affect gameplay, have the host load it and sync via `[SyncMethod]`

---

## 9. Network Calls During Deterministic Execution

### The Problem

HTTP requests, WebSocket messages, or any network I/O during tick processing will:
1. Complete at different times on different clients
2. Potentially return different results (server-side state may change between requests)
3. Fail on some clients but succeed on others (network conditions vary)

### Desync Signature

Catastrophic desync. One client has API response data; another does not.

### Example (WRONG)

```csharp
// During tick processing
public static void OnTick()
{
    var response = httpClient.GetStringAsync("https://api.example.com").Result;
    // DESYNC! Response differs (or one client times out)
    ApplyApiData(response);
}
```

### Correct Alternative

Only the host makes network calls, results are synced:

```csharp
// Host-only tick code
public static void OnTick()
{
    if (IsClient) return;
    Task.Run(async () =>
    {
        var response = await httpClient.GetStringAsync(url);
        _pendingResults.Enqueue(response);
    });
}

// Host-only frame update relays via sync
public void Update()
{
    if (IsClient) return;
    if (_pendingResults.TryDequeue(out var result))
        SyncApplyData(result);
}

[SyncMethod]
public static void SyncApplyData(string data) { /* all clients */ }
```

---

## 10. Floating-Point Non-Determinism

### The Problem

While rare on identical hardware, floating-point arithmetic can produce different results on:
- Different CPU architectures (x86 vs ARM)
- Different .NET JIT compilation paths
- Different FPU register precision settings
- Operations involving `Math.Sin/Cos/Tan/Exp/Log` (platform-specific implementations)

### Desync Signature

Accumulating precision drift. Desyncs may not appear immediately but grow over time as small differences compound.

### Risk Factors

- Complex math in tight loops (physics simulations)
- Transcendental functions (`Math.Sin`, `Math.Pow`)
- Comparing floats with `==` instead of epsilon tolerance

### Mitigation

- Use integer arithmetic where possible
- Round to fixed precision for comparisons
- Use `Mathf.Approximately()` for float comparisons
- Avoid transcendental functions in tick code if possible

---

## 11. String.GetHashCode() for Deterministic Logic

### The Problem

`string.GetHashCode()` is **not deterministic across processes** in .NET Core/.NET 5+. While RimWorld currently uses .NET Framework 4.8 (where it is stable), this is a latent risk:

```csharp
// Potentially non-deterministic across runtimes
int hash = myString.GetHashCode();
int interval = 60000 + Math.Abs(hash % 90000);
```

### Mitigation

If you must hash strings deterministically, use a custom hash function:

```csharp
public static int StableHash(string s)
{
    unchecked
    {
        int hash = 5381;
        foreach (char c in s)
            hash = hash * 33 + c;
        return hash;
    }
}
```

---

## 12. Hediff/Thing Creation at Different Points

### The Problem

Creating Hediffs or Things consumes `Verse.Rand` state. If one client creates a hediff at tick 100 and another creates it at tick 200 (because of different code paths leading to the creation), all subsequent random operations will be offset.

### Desync Signature

`RandState` divergence. The trace shows the same tick but different random states, with the divergence originating from an extra `MakeHediff` or `ThingMaker.MakeThing` call.

### Example (WRONG)

```csharp
// Called from tick code
public static PawnState Get(Pawn pawn)
{
    if (!cache.ContainsKey(pawn))
    {
        // DESYNC! This creates a hediff, consuming random state.
        // If one client calls Get() at a different time, random diverges.
        Hediff_Persona.GetOrAddNew(pawn);
        cache[pawn] = new PawnState(pawn);
    }
    return cache[pawn];
}
```

### Correct Alternative

```csharp
// Safe Get -- never creates hediffs
public static PawnState Get(Pawn pawn)
{
    if (cache.TryGetValue(pawn, out var state)) return state;
    if (!pawn.IsCacheEligible()) return null;
    cache[pawn] = new PawnState(pawn);
    return cache[pawn];
}

// Hediff creation only in Refresh(), which runs identically on all clients
public static void Refresh()
{
    foreach (Pawn pawn in Find.CurrentMap.mapPawns.AllPawnsSpawned
        .OrderBy(p => p.thingIDNumber))  // Deterministic order!
    {
        if (pawn.IsCacheEligible() && !cache.ContainsKey(pawn))
        {
            Hediff_Persona.GetOrAddNew(pawn);  // Same order on all clients
            cache[pawn] = new PawnState(pawn);
        }
    }
}
```

---

## Quick Reference: Anti-Pattern Checklist

| Anti-Pattern | Risk Level | Fix |
|---|---|---|
| `System.Random` in tick code | Critical | Use `Verse.Rand` |
| Dictionary iteration affecting state | Critical | `.OrderBy()` stable key |
| Static mutable state from UI | Critical | MP defaults or SyncField |
| `Task.Run` result in tick code | Critical | Host + SyncMethod relay |
| `DateTime.Now` in tick code | High | Use `GenTicks.TicksGame` |
| `AsParallel()` in tick code | High | Remove, use sequential |
| `Find.CurrentMap` in tick code | High | Skip in MP or use Pawn.Map |
| File I/O in tick code | High | Pre-load or host + sync |
| Network calls in tick code | Critical | Host-only + sync relay |
| Float precision in comparisons | Medium | Integer or epsilon |
| `GetHashCode()` for logic | Medium | Custom stable hash |
| Hediff creation in Get() | High | Move to deterministic Refresh() |
