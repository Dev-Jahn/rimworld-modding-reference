# Threading and Async

This guide covers threading patterns in RimWorld modding, including Unity's main thread constraints, safe async patterns, and practical approaches for background work.

## Unity's Main Thread Requirement

RimWorld runs on Unity, which enforces a strict rule: **most Unity and RimWorld APIs can only be called from the main thread.** Violating this causes crashes, data corruption, or undefined behavior.

### What Must Run on the Main Thread

| Category | Examples |
|---|---|
| **Unity Objects** | `Texture2D`, `Material`, `Shader`, `Graphic`, `GameObject`, `MaterialPropertyBlock` |
| **Game State** | `Find.CurrentMap`, `Find.TickManager`, `Find.World` |
| **Pawn Operations** | `pawn.jobs`, `pawn.needs`, `pawn.health`, `pawn.mindState` |
| **Map Operations** | `map.mapPawns`, `map.thingGrid`, `map.listerThings` |
| **UI** | `Messages.Message()`, `Find.WindowStack`, all GUI drawing |
| **Def Access** | `DefDatabase<T>`, most Def property access |
| **Spawning/Despawning** | `GenSpawn.Spawn()`, `thing.Destroy()` |
| **Save/Load** | `Scribe_*` methods, `ExposeData()` |

### What Can Run Off the Main Thread

| Category | Examples |
|---|---|
| **Network I/O** | HTTP requests, WebSocket connections |
| **File I/O** | Reading/writing files (outside save system) |
| **Pure Computation** | Math, string processing, data transformation |
| **Concurrent Collections** | `ConcurrentDictionary`, `ConcurrentQueue` operations |

## Safe Patterns for Background Work

### Pattern 1: Fire-and-Forget with Queue

The most common pattern for RimWorld mods that need async work: start a background task, enqueue results, dequeue on the main thread.

```csharp
using System.Collections.Concurrent;
using System.Threading.Tasks;

public class MyAsyncService
{
    // Thread-safe queue for passing results to the main thread
    private static readonly ConcurrentQueue<WorkResult> PendingResults = new();

    // Called from main thread (e.g., in a Tick method)
    public static void StartBackgroundWork(WorkRequest request)
    {
        // Capture any main-thread data BEFORE entering the background task
        string pawnName = request.Pawn.Name.ToStringFull;
        IntVec3 position = request.Pawn.Position;

        Task.Run(async () =>
        {
            try
            {
                // SAFE: pure computation and I/O only
                var result = await DoExpensiveWorkAsync(pawnName, position);

                // Enqueue the result for the main thread to consume
                PendingResults.Enqueue(result);
            }
            catch (Exception ex)
            {
                // Log from background thread is safe (Verse.Log is thread-safe)
                Log.Error($"[MyMod] Background work failed: {ex}");
            }
        });
    }

    // Called from main thread every tick (or every N ticks)
    public static void ProcessResults()
    {
        while (PendingResults.TryDequeue(out var result))
        {
            // SAFE: we are on the main thread now
            ApplyResultToGame(result);
        }
    }
}
```

### Pattern 2: Capture-Transform-Apply

Capture game state on the main thread, transform on a background thread, apply on the main thread:

```csharp
public class CaptureTransformApply
{
    public static void ProcessPawnAsync(Pawn pawn)
    {
        // STEP 1: Capture on main thread
        var snapshot = new PawnSnapshot
        {
            Name = pawn.Name.ToStringFull,
            Skills = pawn.skills.skills
                .Select(s => (s.def.defName, s.Level))
                .ToList(),
            MoodLevel = pawn.needs.mood?.CurLevel ?? 0.5f,
            Position = pawn.Position,
        };

        Task.Run(async () =>
        {
            // STEP 2: Transform on background thread
            var analysis = await AnalyzePawnAsync(snapshot);

            // STEP 3: Apply on main thread via queue or LongEventHandler
            LongEventHandler.ExecuteWhenFinished(() =>
            {
                // Safe: guaranteed main thread
                if (pawn.Spawned) // always re-check -- pawn may be gone
                {
                    ApplyAnalysis(pawn, analysis);
                }
            });
        });
    }
}
```

### Pattern 3: Periodic Background Refresh

For data that needs periodic updates from an external source:

```csharp
public class BackgroundRefresher
{
    private static volatile bool _refreshInProgress;
    private static volatile string _latestData;
    private static int _lastRefreshTick;

    public static void TickUpdate()
    {
        // Only refresh every 5 minutes of game time
        int currentTick = Find.TickManager.TicksGame;
        if (currentTick - _lastRefreshTick < 18000) return; // 5 min * 60 tps
        if (_refreshInProgress) return;

        _refreshInProgress = true;
        _lastRefreshTick = currentTick;

        Task.Run(async () =>
        {
            try
            {
                _latestData = await FetchExternalDataAsync();
            }
            finally
            {
                _refreshInProgress = false;
            }
        });
    }

    // Read _latestData from main thread -- volatile ensures visibility
    public static string GetLatestData() => _latestData;
}
```

## Task.Run Usage and Pitfalls

### When to Use Task.Run

Use `Task.Run` for genuinely background work -- I/O-bound operations (HTTP, file) or CPU-intensive computation that would freeze the game if done synchronously.

```csharp
// GOOD: HTTP request in background
Task.Run(async () =>
{
    var response = await httpClient.GetStringAsync(url);
    ProcessResponse(response);
});

// GOOD: expensive computation in background
Task.Run(() =>
{
    var result = ComputePathAnalysis(mapData);
    resultsQueue.Enqueue(result);
});
```

### Common Pitfalls

**Pitfall 1: Accessing game state from background thread**

```csharp
// DANGEROUS: accessing pawn on background thread
Task.Run(() =>
{
    // pawn.Name accesses Unity objects -- may crash or corrupt data
    string name = pawn.Name.ToStringFull; // BAD
    float mood = pawn.needs.mood.CurLevel; // BAD
});

// CORRECT: capture before entering background
string name = pawn.Name.ToStringFull; // capture on main thread
float mood = pawn.needs.mood.CurLevel;
Task.Run(() =>
{
    // use captured values -- safe
    ProcessData(name, mood);
});
```

**Pitfall 2: Modifying game state from background thread**

```csharp
// DANGEROUS: modifying game state from background
Task.Run(() =>
{
    pawn.health.AddHediff(hediffDef); // CRASH
    Messages.Message("Done!", MessageTypeDefOf.NeutralEvent); // CRASH
    thing.Destroy(); // CRASH
});

// CORRECT: enqueue for main thread processing
Task.Run(() =>
{
    var result = DoWork();
    pendingActions.Enqueue(() =>
    {
        pawn.health.AddHediff(hediffDef); // main thread -- safe
        Messages.Message("Done!", MessageTypeDefOf.NeutralEvent);
    });
});
```

**Pitfall 3: Forgetting exception handling**

```csharp
// DANGEROUS: unobserved exceptions silently swallowed
Task.Run(() =>
{
    throw new Exception("This disappears silently");
});

// CORRECT: always handle exceptions
Task.Run(async () =>
{
    try
    {
        await DoWorkAsync();
    }
    catch (Exception ex)
    {
        Log.Error($"[MyMod] Background task failed: {ex}");
    }
});
```

**Pitfall 4: Race conditions with game state**

```csharp
// DANGEROUS: pawn may be destroyed between capture and use
Task.Run(() =>
{
    var result = DoWork();
    // pawn may have been killed/despawned while we were working
    LongEventHandler.ExecuteWhenFinished(() =>
    {
        pawn.health.AddHediff(hediffDef); // may crash if pawn is gone
    });
});

// CORRECT: always re-validate before applying
Task.Run(() =>
{
    var result = DoWork();
    LongEventHandler.ExecuteWhenFinished(() =>
    {
        if (pawn != null && pawn.Spawned && !pawn.Dead)
        {
            pawn.health.AddHediff(hediffDef);
        }
    });
});
```

## Concurrent Data Structures

### ConcurrentDictionary

Thread-safe dictionary for shared state between main thread and background threads:

```csharp
using System.Collections.Concurrent;

// Thread-safe pawn state cache
private static readonly ConcurrentDictionary<Pawn, PawnState> StateCache = new();

// Background thread can read and write
Task.Run(() =>
{
    var state = StateCache.GetOrAdd(pawn, _ => new PawnState());
    state.LastApiResponse = response;
});

// Main thread can also read and write
public void TickUpdate()
{
    foreach (var kvp in StateCache)
    {
        ProcessState(kvp.Key, kvp.Value);
    }
}
```

**Important:** Iteration order of `ConcurrentDictionary` is undefined and varies per runtime. Do not rely on insertion order.

### ConcurrentQueue

The primary mechanism for passing data from background threads to the main thread:

```csharp
private static readonly ConcurrentQueue<Action> MainThreadActions = new();

// Background thread enqueues
Task.Run(() =>
{
    var result = DoWork();
    MainThreadActions.Enqueue(() => ApplyResult(result));
});

// Main thread dequeues and executes
public static void Tick()
{
    while (MainThreadActions.TryDequeue(out var action))
    {
        try
        {
            action();
        }
        catch (Exception ex)
        {
            Log.Error($"[MyMod] Queued action failed: {ex}");
        }
    }
}
```

### When ConcurrentDictionary Is Overkill

For simple scenarios, a regular `Dictionary` with a `lock` can be more efficient:

```csharp
private static readonly Dictionary<string, string> SharedData = new();
private static readonly object DataLock = new();

// Write from background thread
lock (DataLock)
{
    SharedData[key] = value;
}

// Read from main thread
lock (DataLock)
{
    if (SharedData.TryGetValue(key, out var val))
    {
        UseValue(val);
    }
}
```

This avoids the overhead of `ConcurrentDictionary`'s striped locking when contention is low.

## Producer-Consumer Patterns

### Basic Producer-Consumer

```csharp
public class DialogueProcessor
{
    private readonly ConcurrentQueue<DialogueRequest> _requests = new();
    private readonly ConcurrentQueue<DialogueResponse> _responses = new();
    private volatile bool _isProcessing;

    // Producer: main thread creates requests
    public void EnqueueRequest(Pawn speaker, Pawn listener, string context)
    {
        _requests.Enqueue(new DialogueRequest
        {
            SpeakerName = speaker.Name.ToStringFull,
            ListenerName = listener.Name.ToStringFull,
            Context = context,
        });

        if (!_isProcessing)
        {
            _isProcessing = true;
            Task.Run(ProcessRequestsAsync);
        }
    }

    // Consumer: background thread processes requests
    private async Task ProcessRequestsAsync()
    {
        try
        {
            while (_requests.TryDequeue(out var request))
            {
                var response = await GenerateDialogueAsync(request);
                _responses.Enqueue(response);
            }
        }
        finally
        {
            _isProcessing = false;
        }
    }

    // Main thread consumes responses
    public void TickDisplay()
    {
        while (_responses.TryDequeue(out var response))
        {
            DisplayDialogue(response); // main thread -- safe for UI
        }
    }
}
```

### Bounded Producer-Consumer

Prevent unbounded queue growth with capacity limits:

```csharp
public class BoundedProcessor
{
    private const int MaxPendingRequests = 10;
    private readonly ConcurrentQueue<WorkItem> _queue = new();
    private int _pendingCount;

    public bool TryEnqueue(WorkItem item)
    {
        if (Interlocked.CompareExchange(ref _pendingCount, 0, 0) >= MaxPendingRequests)
        {
            return false; // queue is full
        }

        Interlocked.Increment(ref _pendingCount);
        _queue.Enqueue(item);
        return true;
    }

    public void ProcessOne()
    {
        if (_queue.TryDequeue(out var item))
        {
            Interlocked.Decrement(ref _pendingCount);
            Process(item);
        }
    }
}
```

## LongEventHandler

### Purpose

`LongEventHandler` is RimWorld's built-in mechanism for long-running operations that would otherwise freeze the game. It shows a loading screen while the operation runs.

### QueueLongEvent

Use for operations that take a noticeable amount of time (map generation, large data processing):

```csharp
// Simple synchronous long event
LongEventHandler.QueueLongEvent(
    action: () =>
    {
        // This runs on the main thread with a loading screen
        for (int i = 0; i < 10000; i++)
        {
            ProcessThing(things[i]);
        }
    },
    textKey: "MyMod_Processing", // translation key for loading text
    doAsynchronously: false,
    exceptionHandler: null
);

// Async long event (runs on a background thread with loading screen)
LongEventHandler.QueueLongEvent(
    action: () =>
    {
        // This runs on a BACKGROUND thread
        // Do NOT access Unity objects here
        var data = LoadLargeDataFile();
        ProcessData(data);
    },
    textKey: "MyMod_Loading",
    doAsynchronously: true,
    exceptionHandler: (Exception ex) =>
    {
        Log.Error($"[MyMod] Long event failed: {ex}");
    }
);
```

### ExecuteWhenFinished

Schedules an action to run on the main thread after the current long event completes:

```csharp
LongEventHandler.QueueLongEvent(
    action: () =>
    {
        // Background work
        var data = LoadData();

        // Schedule main-thread work for after this event
        LongEventHandler.ExecuteWhenFinished(() =>
        {
            // Guaranteed main thread
            ApplyDataToGame(data);
            Messages.Message("Data loaded!", MessageTypeDefOf.NeutralEvent);
        });
    },
    textKey: "MyMod_Loading",
    doAsynchronously: true,
    exceptionHandler: null
);
```

**Critical:** `ExecuteWhenFinished` callbacks must validate that referenced objects still exist. Game state may have changed while the background work was running.

### When to Use LongEventHandler vs Task.Run

| Use Case | Approach |
|---|---|
| Show loading screen to user | `LongEventHandler.QueueLongEvent` |
| Background work during gameplay | `Task.Run` + `ConcurrentQueue` |
| Startup initialization | `LongEventHandler.QueueLongEvent` |
| Periodic background refresh | `Task.Run` with tick-based scheduling |
| One-shot async operation | `Task.Run` + `ExecuteWhenFinished` |

## Thread Safety with Harmony Patches

### Harmony Patches and Threading

Harmony patches run on whatever thread calls the original method. If you patch a method that could be called from a background thread (e.g., by RimThreaded or your own async code), your patch must be thread-safe.

```csharp
// Thread-safe Harmony postfix
[HarmonyPatch(typeof(SomeClass), nameof(SomeClass.SomeMethod))]
public static class MyPatch
{
    // Thread-safe: uses ConcurrentDictionary
    private static readonly ConcurrentDictionary<int, int> CallCounts = new();

    [HarmonyPostfix]
    public static void Postfix(int __instanceId)
    {
        CallCounts.AddOrUpdate(__instanceId, 1, (_, count) => count + 1);
    }
}
```

### Patches That Must Be Main-Thread Only

If your patch accesses Unity objects or game state, it is inherently main-thread-only. This is fine for most RimWorld patches, since the base game is single-threaded:

```csharp
[HarmonyPatch(typeof(Pawn), nameof(Pawn.Tick))]
public static class PawnTickPatch
{
    [HarmonyPostfix]
    public static void Postfix(Pawn __instance)
    {
        // This is safe because Pawn.Tick is always called from the main thread
        // in vanilla RimWorld
        __instance.health.AddHediff(myHediffDef);
    }
}
```

**Warning:** If a user runs RimThreaded (which moves tick methods to background threads), main-thread-only patches may break. This is generally considered RimThreaded's problem, not yours.

## Why Most RimWorld Operations Must Be on the Main Thread

### Unity's Architecture

Unity uses a single-threaded rendering and game loop model. The Unity engine itself is not thread-safe:

- `UnityEngine.Object` (base of `GameObject`, `Texture`, `Material`) checks for thread access
- The rendering pipeline can only be driven from the main thread
- Physics queries are main-thread-only
- UI (IMGUI) is main-thread-only

### RimWorld's Architecture

Built on top of Unity, RimWorld adds additional single-threaded assumptions:

- **Game ticks** run sequentially on the main thread. `Pawn.Tick()`, `Map.MapUpdate()`, etc. all assume single-threaded access.
- **The Thing system** (`GenSpawn`, `ThingGrid`, `ListerThings`) uses non-thread-safe collections internally.
- **Pathfinding** shares state between requests and is not thread-safe.
- **Save/Load** (`ExposeData`, `Scribe_*`) uses global static state and is inherently single-threaded.
- **Def database** uses non-concurrent collections.

### What RimWorld 1.6 Changed

RimWorld 1.6 introduced variable tick rates where off-screen pawns tick less frequently, but this is still single-threaded. It is not multithreading -- it is selective tick skipping on the main thread.

## Real-World Example: RimTalk's Threading Model

RimTalk (this project) demonstrates a practical threading architecture for mods that need async I/O:

```
Main Thread                          Background Thread
-----------                          -----------------
TalkService.GenerateTalk()
  -> Build prompt (main thread)
  -> Capture all pawn data
  -> Task.Run() ----+
                    |
                    +-> AIService.ChatStreaming()
                    |     -> HTTP request to LLM API
                    |     -> Parse streaming response
                    |     -> Enqueue TalkResponse objects
                    |        into ConcurrentQueue
                    |
  <- Tick every 0.5s                      |
  TalkService.DisplayTalk()               |
    -> Dequeue TalkResponse               |
    -> Create PlayLogEntry (main thread)  |
    -> Display bubble (main thread)       |
    -> Apply mood effects (main thread)   |
```

Key design decisions:

1. **Prompt building** happens on the main thread because it accesses pawn data
2. **API calls** happen on background threads because they involve network I/O
3. **Response display** happens on the main thread because it modifies game state
4. **ConcurrentQueue** bridges the two threads safely
5. **Pawn data is captured** (snapshotted) before entering the background thread

## Summary of Thread Safety Rules

1. **Never access Unity objects from background threads** -- capture data first
2. **Never modify game state from background threads** -- enqueue actions for the main thread
3. **Use ConcurrentQueue for thread-to-thread communication** -- simple and reliable
4. **Always handle exceptions in background tasks** -- unobserved exceptions are silently lost
5. **Re-validate game objects before applying results** -- pawns can die, maps can unload
6. **Use LongEventHandler for operations that need a loading screen**
7. **Use volatile or Interlocked for simple shared flags** -- avoid full locks when possible
8. **Prefer ConcurrentQueue over ConcurrentDictionary** for producer-consumer patterns
9. **Log.Error and Log.Message are thread-safe** -- use them freely for diagnostics
10. **Test your mod without RimThreaded** -- do not assume multithreaded tick execution
