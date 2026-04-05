# Debugging Desyncs

This document covers how desync detection works in the RimWorld Multiplayer mod, how to read desync reports, and a systematic workflow for tracking down and fixing desync causes.

---

## 1. How Desync Detection Works

### The SyncCoordinator

The Multiplayer mod runs a `SyncCoordinator` on each client that continuously monitors three dimensions of game state:

1. **Random Number States** -- The RNG state for `Verse.Rand` (world-level, per-map, and command-level). After each tick, clients record the current random state.

2. **Stack Traces** -- At configurable checkpoints during simulation, the mod captures call stacks. These represent the execution path taken.

3. **Execution Hashes** -- Compact hash values computed from the sequence of operations performed during a tick. Rather than comparing full state, the hash provides a fast check for divergence.

### ClientSyncOpinion

Each client produces a `ClientSyncOpinion` object per tick (or per batch of ticks) containing:
- The tick number
- Random state hashes (world, commands, and each map)
- Execution trace data
- Any additional diagnostic info

These opinions are exchanged between clients. When two clients' opinions for the same tick differ, a desync is detected.

### Detection Flow

```
Tick N completes on Client A and Client B
  --> Each client computes ClientSyncOpinion for tick N
  --> Opinions are exchanged via the server
  --> SyncCoordinator compares opinions
  --> If RandState or ExecutionHash differ:
        --> Desync notification shown to player
        --> Desync report generated and saved
        --> Client notifies server
```

---

## 2. Desync Report Location

Desync reports are saved to the `MpDesyncs` folder, located next to the game's save folder:

- **Windows**: `%APPDATA%\..\LocalLow\Ludeon Studios\RimWorld by Ludeon Studios\MpDesyncs\`
- **Linux**: `~/.config/unity3d/Ludeon Studios/RimWorld by Ludeon Studios/MpDesyncs/`
- **macOS**: `~/Library/Application Support/Ludeon Studios/RimWorld by Ludeon Studios/MpDesyncs/`

Each desync generates a folder or ZIP file named with a timestamp.

---

## 3. Anatomy of a Desync Report

A desync report typically contains:

### Header Information
```
Desync Tick: 145832
RimWorld Version: 1.5.4104
Multiplayer Version: 0.9.3
OS: Windows 10
```

### Mod List
Complete list of loaded mods with versions, in load order. Critical for reproducing the desync.

### Random State Comparison
```
=== Random State at Tick 145832 ===
Local:
  World RandState: 0x4A2B3C1D
  Map 0 RandState: 0x7E8F9A0B
  Command RandState: 0x1234ABCD

Remote:
  World RandState: 0x4A2B3C1D    <-- matches
  Map 0 RandState: 0x5C6D7E8F    <-- DIVERGED
  Command RandState: 0x1234ABCD   <-- matches
```

In this example, the Map 0 random state diverged, indicating something on Map 0 consumed random state differently between clients.

### Execution Traces

The most valuable diagnostic data. Two side-by-side traces showing what each client executed:

```
=== Local Trace ===
  Tick 145831:
    RimWorld.Pawn.TickRare() [hash: 0xABCD]
    RimWorld.Pawn_JobTracker.JobTrackerTick() [hash: 0x1234]
    MyMod.Patch.DoSomething() [hash: 0x5678]
    Verse.Rand.Range(0, 10) -> consumed
    ...

=== Remote Trace ===
  Tick 145831:
    RimWorld.Pawn.TickRare() [hash: 0xABCD]
    RimWorld.Pawn_JobTracker.JobTrackerTick() [hash: 0x1234]
    MyMod.Patch.DoSomething() [hash: 0x5678]
    MyMod.Patch.ExtraCall() [hash: 0x9999]     <-- EXTRA CALL
    Verse.Rand.Range(0, 10) -> consumed
    ...
```

Here, the remote client executed `ExtraCall()` which the local client did not. This extra call likely consumed random state or modified game state, causing the divergence.

---

## 4. Reading Desync Traces

### Step 1: Find the Divergence Point

Scan the traces from top to bottom, comparing local and remote side by side. The first line where they differ is the divergence point.

### Step 2: Identify the Cause Category

| Trace Pattern | Likely Cause |
|---|---|
| Extra `Rand.Range` / `Rand.Value` call | Random consumption mismatch |
| Different branch in an if/else | Condition depends on local state |
| One side has extra method call | Code path differs (e.g., UI-gated check) |
| Both match but RandState differs | Random consumed in code not shown in trace |
| Traces identical but hash differs | Very subtle difference (float precision, etc.) |

### Step 3: Trace Back to Your Mod

Search the trace for your mod's namespace. If your mod appears at or before the divergence point, the bug is likely in your code. If the divergence occurs in vanilla or another mod's code, your mod may have set up state incorrectly earlier.

---

## 5. Common Desync Signatures and Their Causes

### Signature: Immediate Desync on Game Start

**Cause**: Static constructor or initialization code that differs between clients. Often settings-dependent initialization or file loading.

**Fix**: Ensure all initialization code is deterministic. Move settings-dependent init behind host-only guards.

### Signature: Desync After UI Interaction

**Cause**: A button click, slider change, or menu selection modified game state locally without syncing.

**Fix**: Add `[SyncMethod]`, `[SyncField]`, or `[SyncDelegate]` to the interaction.

### Signature: Gradual Desync (Works for Minutes, Then Desyncs)

**Cause**: Slow random state drift, usually from:
- Occasional hediff/thing creation at different times
- Dictionary iteration order diverging after enough insert/delete cycles
- Timer-based checks using `DateTime.Now` that occasionally trigger on one client but not another

**Fix**: Check all timer code, all collection iterations, and all object creation in tick paths.

### Signature: Desync Exactly When AI Talks / API Responds

**Cause**: API response data injected into game state without proper sync relay.

**Fix**: Use the host-only async + SyncMethod relay pattern.

### Signature: Desync After Saving/Loading

**Cause**: ExposeData implementation differs between what is saved and what is loaded, or transient state is not properly rebuilt after load.

**Fix**: Verify all IExposable implementations. Ensure transient state is reconstructed deterministically in PostLoadInit.

### Signature: RandState Diverges by Exactly N Calls

**Cause**: One client made N extra random calls. Count the difference and search for code that conditionally calls random operations.

**Fix**: Find the conditional random call and make it unconditional or guard it consistently.

---

## 6. Step-by-Step Desync Debugging Workflow

### Phase 1: Reproduce

1. **Minimal mod list**: Strip down to only your mod + Multiplayer + dependencies.
2. **Save early**: Make a save just before the desync typically occurs.
3. **Note the tick**: Record the exact tick number from the desync report.
4. **Reproduce 3 times**: Ensure the desync is consistent, not random.

### Phase 2: Isolate

5. **Check the trace**: Open the desync report and find the divergence point.
6. **Search for your namespace**: Is your mod's code at or near the divergence?
7. **Categorize**: Which anti-pattern does the divergence match? (See anti-patterns document.)
8. **Binary search**: If unsure which of your patches is responsible, disable half your Harmony patches and test again. Repeat until you find the problematic patch.

### Phase 3: Diagnose

9. **Add logging**: Add temporary `Logger.Message($"[MP DEBUG] tick={GenTicks.TicksGame} ...")` calls around the suspected area.
10. **Compare logs**: Run both clients and compare their log output line by line.
11. **Check random state**: Add `Logger.Message($"RandState: {Rand.StateCompressed}")` before and after suspected code.
12. **Verify collection order**: Log iteration order of any collections used in the area.

### Phase 4: Fix

13. **Apply the fix**: Use the correct pattern from the common-patterns document.
14. **Test extensively**: Play for 15+ minutes with the fix to ensure no delayed desyncs.
15. **Test edge cases**: Save/load during MP, changing game speed, pausing/unpausing, player joining mid-game.

### Phase 5: Verify

16. **Full mod list test**: Re-add other mods and test again.
17. **Different scenarios**: Test with different map sizes, pawn counts, and game states.
18. **Stress test**: Run at high speed (4x) for extended periods.

---

## 7. Built-in Multiplayer Debug Tools

### In-Game Debug Menu

The Multiplayer mod adds debug actions accessible from the debug menu (requires dev mode):

- **Force Desync Check**: Manually triggers a state comparison without waiting for the normal interval.
- **Show Sync Info**: Displays current sync state, including registered SyncMethods and SyncFields.
- **Log Rand State**: Outputs current random state to the log.

### Developer Console Commands

Access via the Multiplayer mod's developer console:

- Trace enable/disable for specific sync handlers
- Force state dump at specific ticks
- Network packet inspection

### Log Markers

The MP mod logs important sync events. Search your `Player.log` for:

```
[Multiplayer] Desync at tick ...
[Multiplayer] RandState mismatch ...
[Multiplayer] Sync handler error ...
[Multiplayer] No writer for type ...
```

---

## 8. Reproducing Desyncs Reliably

### Method 1: Deterministic Save

1. Host a game and save immediately.
2. Have the client join.
3. Load the save -- both clients should be in identical state.
4. Let the game run. If a desync occurs, it is caused by post-load tick processing.
5. Adjust: if the desync only occurs after specific actions, note the sequence.

### Method 2: Replay

The MP mod supports replay of saved game sessions. If you have a replay file from a session that desynced:

1. Play the replay to just before the desync tick.
2. Enable verbose logging.
3. Let it continue past the desync point.
4. Examine logs.

### Method 3: Artificial Desync Triggers

Add temporary code to force a specific condition on one client:

```csharp
// TEMPORARY DEBUG CODE -- remove before release!
if (MP.IsHosting && GenTicks.TicksGame == 5000)
{
    Logger.Message($"[HOST] State dump: {GetStateHash()}");
}
if (!MP.IsHosting && GenTicks.TicksGame == 5000)
{
    Logger.Message($"[CLIENT] State dump: {GetStateHash()}");
}
```

### Method 4: Two Instances on One Machine

Run two RimWorld instances on the same computer:

1. Copy your RimWorld installation to a second directory.
2. Launch the first instance and host.
3. Launch the second instance and connect via `localhost`.
4. This gives you two Player.log files and two sets of debug output.

---

## 9. Advanced: Custom Desync Diagnostics

For mods with complex state, you can add your own state hashing to the desync detection system:

```csharp
// During tick processing, log your mod's state hash
public static void OnTick()
{
    if (!MP.IsInMultiplayer) return;

    int stateHash = ComputeMyModStateHash();
    Logger.Message($"[RimTalk] Tick {GenTicks.TicksGame} StateHash: {stateHash}");
}

private static int ComputeMyModStateHash()
{
    int hash = 17;
    foreach (var pawn in Cache.Keys.OrderBy(p => p.thingIDNumber))
    {
        var state = Cache.Get(pawn);
        hash = hash * 31 + pawn.thingIDNumber;
        hash = hash * 31 + state.ResponseCount;
        hash = hash * 31 + (state.IsGeneratingTalk ? 1 : 0);
    }
    return hash;
}
```

Compare this hash between clients to quickly determine if your mod's state has diverged, even before the game detects a formal desync.

---

## 10. Desync Prevention Checklist

Before each release, verify:

- [ ] All `[SyncMethod]` bodies are deterministic (no Random, DateTime, File, Network)
- [ ] All dictionary/set iterations in tick code use `.OrderBy()` on a stable key
- [ ] No UI state (`Find.CurrentMap`, `Find.Selector`, etc.) is read during ticks
- [ ] All async results are relayed through SyncMethods
- [ ] `Verse.Rand` is used (not `System.Random`) in all tick-level code
- [ ] Hediff/Thing creation happens at deterministic points in identical order
- [ ] Settings affecting simulation use MP-safe defaults, not local values
- [ ] All custom types used in SyncMethods have SyncWorkers
- [ ] `ExposeData()` implementations are consistent (save == load)
- [ ] No conditional compilation paths that differ between builds but run on same MP version

---

## References

- [Desync wiki (Zetrith)](https://github.com/Zetrith/Multiplayer/wiki/Desyncs)
- [Determinism and Desyncs (DeepWiki)](https://deepwiki.com/rwmt/Multiplayer/7-determinism-and-desyncs)
- [SyncCoordinator source](https://github.com/rwmt/Multiplayer/blob/master/Source/Client/Desyncs/SyncCoordinator.cs)
- [Multiplayer FAQ](https://rimworldmultiplayer.com/about/faq/)
