# RimTalk-Specific Multiplayer Considerations

This document analyzes every component of RimTalk's codebase for multiplayer compatibility issues, documents the solutions already implemented (in the `#if MULTIPLAYER` build), and identifies remaining risks and future work.

---

## 1. Architecture Overview in MP Context

RimTalk's architecture has a natural split that maps well to MP:

```
HOST-ONLY (non-deterministic)          ALL CLIENTS (deterministic)
================================       ================================
AI Service (API calls)                 Cache.Refresh() (hediff creation)
Pawn Selection (weighted random)       DisplayTalk() (queue consumption)
Prompt Building (template rendering)   CreateInteraction() (PlayLogEntry)
Background Task (Task.Run)             Thought application
API History (logging)                  TalkHistory (spoken/ignored tracking)
Settings (generation decisions)        WorldComponent (text storage)
```

The key architectural decision: **Only the host generates dialogue. Results are synced to all clients via SyncMethod.**

---

## 2. Component-by-Component Analysis

### 2.1 TalkService (`Source/Service/TalkService.cs`)

**Current MP Handling**:
- `GenerateTalk()` -- Runs on host only (guarded by `if (IsClient) return` in TickManagerPatch)
- `GenerateAndProcessTalkAsync()` -- Background thread on host. When `MULTIPLAYER` is defined, responses are enqueued to `PendingMpResponses` (ConcurrentQueue) instead of directly to pawn state
- `FlushOnePendingMpResponse()` -- Called from GameComponentUpdate (non-simulation). Dequeues one response per 0.5-second interval and calls `SyncApplyInteraction`
- `DisplayTalk()` -- In MP, skipped on clients for interaction creation; only used on host for state tracking

**Remaining Risks**:
- `AddResponsesToHistory()` runs on the background thread. `TalkHistory` is modified by both host (here) and all clients (via DisplayTalk). In MP, only the host writes to TalkHistory from the async path, which is safe since clients get their history updates through the sync path.
- `AnyPawnHasPendingResponses()` checks both `HasPendingMpSync` and `Cache.GetAll()`. The `HasPendingMpSync` flag is host-only state, which is correct since it guards host-only code.

**Assessment**: Well-handled. The host-only generation + ConcurrentQueue + SyncMethod relay pattern is correctly implemented.

### 2.2 MultiplayerBridge (`Source/Multiplayer/MultiplayerBridge.cs`)

**Sync Methods Registered**:

1. `SyncApplyInteraction(int initiatorId, string text, int interactionTypeInt, int targetPawnId, string originalIdStr)` -- Core sync method. Creates PlayLogEntry, applies thoughts, stores text in WorldComponent, and updates ApiHistory. Runs on ALL clients.

2. `SyncSetPersona(int pawnId, string personality, float chattiness)` -- Syncs persona edits from the PersonaEditorWindow.

3. `SyncCustomDialogue(int initiatorId, int recipientId, string message)` -- Syncs player-initiated custom dialogue.

**Assessment**: These three SyncMethods cover the primary game-state-affecting interactions. Parameters are all primitives (int, string, float), avoiding the need for custom SyncWorkers.

### 2.3 MpSettings (`Source/Multiplayer/MpSettings.cs`)

**Strategy**: Hardcoded safe defaults for simulation-affecting settings.

```csharp
// Always apply effects in MP -- prevents divergence from different settings
public static bool ApplyMoodAndSocialEffects => !MultiplayerBridge.IsMultiplayer || true;
public static bool DisplayTalkWhenDrafted => !MultiplayerBridge.IsMultiplayer || true;
```

Host-only settings (AllowSlavesToTalk, etc.) use local `Settings.Get()` because they only affect host-only code paths (pawn selection, generation decisions).

**Assessment**: Correct approach. Avoids complex settings sync while maintaining determinism.

### 2.4 Cache (`Source/Data/Cache.cs`)

**MP-Critical Issues and Solutions**:

1. **ConcurrentDictionary Iteration**: `PawnCache` is a `ConcurrentDictionary<Pawn, PawnState>`. Iteration order is undefined. Fixed in `DisplayTalk()` with `.OrderBy(p => p.thingIDNumber)`.

2. **System.Random Usage**: `Cache.GetRandomWeightedPawn()` uses `System.Random`. This is safe because it is only called from `PawnSelector.SelectNextAvailablePawn()`, which runs only on the host (guarded in TickManagerPatch).

3. **Hediff Creation in Get()**: Previously, `Cache.Get()` could call `Hediff_Persona.GetOrAddNew()`, consuming `Verse.Rand` non-deterministically. Fixed: `Get()` no longer creates hediffs. Hediff creation only happens in `Cache.Refresh()`, which runs at a fixed interval on ALL clients in the same tick.

4. **Cache.Refresh() Ordering**: New pawns are added in `thingIDNumber` order:
   ```csharp
   foreach (Pawn pawn in Find.CurrentMap.mapPawns.AllPawnsSpawned
       .OrderBy(p => p.thingIDNumber))
   ```
   This ensures hediff creation consumes `Verse.Rand` identically on all clients.

5. **InitializePlayerPawn()**: Uses `Rand.PushState(42)` to isolate PawnGenerator's random consumption from the main game state.

**Remaining Risks**:
- `NameCache` is a ConcurrentDictionary keyed by string. If iterated (it is not currently iterated in order-sensitive code), it could cause issues.
- `Cache.Get()` creates a new PawnState for eligible pawns not yet in cache. If one client calls Get() for a pawn before Refresh() adds it, the PawnState exists on that client but not others. However, PawnState creation does not consume random or modify game state, so this is safe.

**Assessment**: Well-handled after the fixes. The key fix was moving hediff creation out of Get() and into Refresh().

### 2.5 PawnState (`Source/Data/PawnState.cs`)

**MP-Critical Issues**:

1. **CanDisplayTalk()**: In MP, skips UI-dependent checks:
   ```csharp
   if (MultiplayerBridge.IsMultiplayer)
   {
       if (!Pawn.Spawned || Pawn.Dead) return false;
       if (!MpSettings.DisplayTalkWhenDrafted && Pawn.Drafted) return false;
       return TalkInitiationWeight > 0;
   }
   ```
   This avoids using `WorldRendererUtility.CurrentWorldRenderMode` and `Find.CurrentMap`, which are local UI state.

2. **TalkResponses Queue**: Uses `lock (_responseLock)` for thread safety. In MP, the host writes responses, and the sync method (executing on all clients) reads them.

3. **TalkRequests (LinkedList)**: Modified by patches (ThoughtPatch, BattleLogPatch, etc.) during tick processing. Since these patches run on all clients identically, the TalkRequests list should be identical across clients. However, requests are only consumed by the host (for AI generation).

**Remaining Risks**:
- `ConsumeTalk()` modifies `ApiHistory`. On the host, `ApiHistory` has entries from AI calls. On clients, it does not. The `#if MULTIPLAYER` block handles this by creating display-only entries for clients.
- `IgnoreAllTalkResponses()` is called from `MentalStatePatch`, which is guarded by `if (IsClient) return`. This means clients do not ignore responses when a pawn enters a mental state. But since clients do not have responses (they come via SyncMethod), this is safe.

**Assessment**: Properly handled. The split between host-side and client-side state management is correct.

### 2.6 TickManagerPatch (`Source/Patch/TickManagerPatch.cs`)

**MP Flow**:

```
Postfix (ALL clients):
  - Counter.Tick++ (deterministic)
  - Stats.Update() (deterministic)
  - Cache.Refresh() (deterministic, includes hediff creation)
  - TalkHistory.Clear() daily (deterministic)
  - CustomDialogueService.Tick() (deterministic)
  - DisplayTalk() -- host only processes interactions; clients skip

Host-Only Section:
  - API key check
  - HasPendingMpSync guard -- prevents new generation while syncing
  - UserRequestPool processing
  - PawnSelector.SelectNextAvailablePawn()
  - TalkService.GenerateTalk()
```

**Assessment**: Correctly structured. The `if (IsClient) return` guard separates deterministic (all clients) from non-deterministic (host-only) code.

### 2.7 AIService (`Source/Service/AIService.cs`)

**MP Relevance**: This service makes HTTP requests to LLM APIs. It is only called from `TalkService.GenerateTalk()`, which is host-only.

**Assessment**: No MP-specific changes needed. The service is inherently host-only.

### 2.8 Harmony Patches

#### ThoughtPatch (`Source/Patch/ThoughtPatch.cs`)

**Risk**: `ThoughtTracker.TryMarkAsProcessed()` calls `Hediff_Persona.GetOrAddNew()`, which could consume random. However, `Hediff_Persona.GetOrAddNew()` only creates a new hediff if one does not exist. Since `Cache.Refresh()` ensures all eligible pawns have hediffs before thought patches fire, this should not trigger new hediff creation during normal operation.

**Additional Risk**: `TryMarkAsSpoken()` modifies `_spokenThoughtTicks` dictionary and also modifies nearby pawns' hediff data. This runs on ALL clients (it is tick-level code from ThoughtHandler patches). The deterministic interval calculation uses:
```csharp
int deterministicInterval = 60000 + Math.Abs((pawn.thingIDNumber * 31 + key.GetHashCode()) % 90000);
```
Note: `string.GetHashCode()` is deterministic in .NET Framework 4.8 but could be non-deterministic in .NET Core. For RimWorld's current runtime, this is safe.

**Assessment**: Functional but has latent risk from `GetHashCode()` dependency.

#### BattleLogPatch (`Source/Patch/BattleLogPatch.cs`)

**Risk**: Adds `TalkRequest`s to multiple pawns' states. This runs on all clients (during BattleLog.Add which is tick-level). As long as `AddTalkRequest()` is deterministic, this is safe. TalkRequests are only consumed by the host.

**Assessment**: Safe. Requests accumulate identically on all clients but are only consumed on the host.

#### SkillLearnPatch (`Source/Patch/SkillLearnPatch.cs`)

**Risk**: Uses a static field `_previousLevel` to detect level-ups. If two pawns level up in the same tick, the static variable could be overwritten between Prefix and Postfix calls. However, `SkillRecord.Learn` is called sequentially during tick processing, so the Prefix-Postfix pair is atomic per call.

**Assessment**: Safe in single-threaded tick processing.

#### MentalStatePatch (`Source/Patch/MentalStatePatch.cs`)

**Current MP Handling**: Guarded by `if (IsClient) return`. Only the host clears talk responses on mental state start.

**Risk**: If the host clears responses but clients do not, the response queues could diverge. However, in MP, clients do not have locally-generated responses (all responses come via SyncMethod), so there is nothing to clear.

**Assessment**: Correct.

#### FloatMenuPatch (`Source/Patch/FloatMenuPatch.cs`)

**Current MP Handling**: The float menu opens a `CustomDialogueWindow`, which is local UI. The window's `SendDialogue()` calls `SyncCustomDialogue`, which syncs to all clients.

**Assessment**: Correctly implemented. The float menu action (open window) is UI-only. The game-state-affecting action (dialogue submission) is synced.

#### PawnGizmoPatch (`Source/Patch/PawnGizmoPatch.cs`)

**Current MP Handling**: The gizmo opens a `CustomDialogueWindow`. Same flow as FloatMenuPatch.

**Assessment**: Correct. The gizmo action is UI-only; the resulting dialogue is synced.

### 2.9 CustomDialogueService (`Source/Service/CustomDialogueService.cs`)

**MP Flow**:
1. Player opens CustomDialogueWindow (local UI)
2. Player types text and clicks Send
3. In MP: calls `SyncCustomDialogue(initiatorId, recipientId, message)`
4. SyncMethod executes `CustomDialogueService.ExecuteDialogue()` on all clients
5. `ExecuteDialogue()` adds a `TalkRequest` with `TalkType.User` to the recipient pawn

**Risk**: `PendingDialogues` dictionary is used for walk-to-target behavior. In MP, `SyncCustomDialogue` bypasses the pending dialogue mechanism entirely (the sync method calls `ExecuteDialogue` directly). This means the pawn does not walk to the target in MP -- the dialogue is immediate regardless of distance.

**Assessment**: Functional but with a behavioral difference: in singleplayer, the pawn walks to the target first; in MP, the dialogue is submitted immediately. This is an acceptable tradeoff since coordinating a walk-then-talk flow across clients would be significantly more complex.

### 2.10 PersonaService / Hediff_Persona

**MP Relevance**: Persona data (personality text, chattiness weight) is stored in a `Hediff_Persona` on each pawn. Changes are synced via `SyncSetPersona`.

**Hediff Creation**: `Hediff_Persona.GetOrAddNew()` calls `HediffMaker.MakeHediff()` (consumes random) and `Constant.Personalities.RandomElement()` (consumes random). This is safe because creation only happens in `Cache.Refresh()`, which runs identically on all clients in deterministic order.

**Assessment**: Correctly implemented.

### 2.11 RimTalkWorldComponent

**MP Relevance**: Stores dialogue text for PlayLogEntry objects. `SetTextFor()` is called from `SyncApplyInteraction()`, which runs on all clients. All clients store the same text for the same log entry.

**Risk**: `_keyInsertionOrder` (Queue) and `RimTalkInteractionTexts` (Dictionary) must be modified identically on all clients. Since they are only modified from SyncApplyInteraction (which executes identically on all clients), this is safe.

**Assessment**: Correct.

### 2.12 PlayLogEntry_RimTalkInteraction

**MP Handling**: In MP, the constructor that takes a `text` parameter is used (from SyncApplyInteraction). In singleplayer, the constructor that calls `TalkService.GetTalk()` is used.

**Assessment**: Correctly split between MP and SP constructors.

### 2.13 Settings / Settings UI

**MP Handling**: When `IsClient` is true, the settings window displays a message ("Settings are managed by the host") and returns. Clients cannot modify settings.

**Risk**: If a client somehow modifies local settings (e.g., via XML file editing), it would not affect MP behavior because:
1. Host-only settings only run on the host
2. Simulation-affecting settings use MpSettings (hardcoded defaults)

**Assessment**: Adequate.

---

## 3. Remaining Issues and Risks

### 3.1 PawnSelector.SelectNextAvailablePawn()

Iterates `Cache.Keys` (ConcurrentDictionary) without explicit ordering:
```csharp
foreach (var pawn in Cache.Keys)
```

This is safe ONLY because it runs exclusively on the host. If this code ever runs on clients, the iteration order would differ and cause desyncs.

### 3.2 TalkHistory Static State

`TalkHistory` uses static dictionaries (`_spokenTicks`, `_ignoredIds`). Modified by:
- `AddSpoken()` -- from `ConsumeTalk()` (DisplayTalk path)
- `AddIgnored()` -- from `IgnoreTalkResponse()`
- `Clear()` -- from TickManagerPatch (daily, all clients)
- `GetSpokenTick()` -- from DisplayTalk (checked on all clients)
- `IsTalkIgnored()` -- from DisplayTalk (checked on all clients)

In MP, `DisplayTalk()` runs on host only for interaction creation, but `ConsumeTalk()` still runs on host. Clients run `ConsumeTalk()` through the sync path. The question is: do host and client TalkHistory states match?

**Current behavior**: The host adds entries to TalkHistory via ConsumeTalk (from DisplayTalk). Clients add entries through the SyncApplyInteraction path (which does not currently call TalkHistory.AddSpoken). However, clients do not check TalkHistory for display decisions (they use the sync path), so the divergence is tolerable.

### 3.3 ApiHistory Divergence

ApiHistory on the host has full AI request/response data. Clients have only display-only entries created in ConsumeTalk or SyncApplyInteraction. This is intentional -- ApiHistory is used for the debug window (host-only in practice) and the overlay (which shows whatever each client has).

### 3.4 Counter.Tick

`Counter.Tick` is incremented in TickManagerPatch on ALL clients. If it is used for any purpose beyond timing (e.g., as a random seed), it must remain identical. Currently it is only used for interval checking, which is safe.

### 3.5 Stats

`Stats.Update()` runs on all clients. Stats track call counts and token counts, which are only updated from the host's AI calls. The client Stats will show zeros, which is acceptable for a UI-only display.

---

## 4. Proposed Architecture Improvements

### 4.1 Add MP Guard to PawnSelector Iteration

Even though PawnSelector only runs on host, adding explicit ordering is defensive:

```csharp
// In SelectNextAvailablePawn:
foreach (var pawn in Cache.Keys.OrderBy(p => p.thingIDNumber))
```

### 4.2 Consider SyncField for Critical Settings

If future requirements demand that settings like TalkInterval be visible to clients (e.g., for a "time until next talk" display), sync them via SyncField or a periodic SyncMethod:

```csharp
[SyncMethod]
public static void SyncTalkInterval(int interval)
{
    _sharedTalkInterval = interval;
}
```

### 4.3 Handle Client Overlay Better

Currently, the overlay on client side shows limited data. Consider having the host periodically sync a summary:

```csharp
[SyncMethod]
public static void SyncOverlaySummary(string json)
{
    // Client updates its overlay display
    Overlay.UpdateFromHostSummary(json);
}
```

### 4.4 Walking Dialogue in MP

The current "instant dialogue" behavior in MP (skipping the walk-to-target) could be improved:

```csharp
[SyncMethod]
public static void SyncStartWalkToDialogue(int initiatorId, int recipientId, string message)
{
    // All clients: make pawn walk to target
    Pawn initiator = FindPawnById(initiatorId);
    Pawn recipient = FindPawnById(recipientId);
    CustomDialogueService.PendingDialogues[initiator] =
        new PendingDialogue(recipient, message);
    Job job = JobMaker.MakeJob(JobDefOf.Goto, recipient);
    initiator.jobs.TryTakeOrderedJob(job);
}
```

### 4.5 Replace string.GetHashCode() in Hediff_Persona

Replace with a stable hash function:

```csharp
private static int StableStringHash(string s)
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

## 5. Testing Checklist for RimTalk MP

### Basic Functionality
- [ ] Host generates dialogue; client sees it
- [ ] Custom dialogue window works for both host and client
- [ ] Persona editor works for both host and client
- [ ] Settings UI shows "managed by host" for client
- [ ] Overlay displays on both host and client

### Desync Prevention
- [ ] Play for 15+ minutes at normal speed without desync
- [ ] Play for 5+ minutes at 4x speed without desync
- [ ] Save and reload during MP session without desync
- [ ] Client joins mid-game without desync
- [ ] Multiple dialogues generated back-to-back without desync

### Edge Cases
- [ ] Host disables RimTalk mid-game (client should see no new dialogues)
- [ ] Pawn dies while dialogue is pending (should not crash)
- [ ] Pawn leaves map while dialogue is pending
- [ ] Multiple clients connected simultaneously
- [ ] Client disconnects and reconnects
- [ ] API error during generation (should not affect client)
- [ ] Rapid custom dialogue submissions from multiple clients

### Performance
- [ ] Large colony (20+ pawns) with frequent dialogue
- [ ] Multiple maps with pawns on different maps
- [ ] Long play session (1+ hour) without accumulating state drift

---

## 6. Summary of Current MP Safety

| Component | Status | Notes |
|---|---|---|
| AI Generation | Safe | Host-only, synced via SyncMethod |
| Dialogue Display | Safe | Deterministic ordering, MP guards |
| Custom Dialogue | Safe | SyncCustomDialogue handles it |
| Persona Editor | Safe | SyncSetPersona handles it |
| Cache | Safe | Deterministic refresh, ordered hediff creation |
| Settings | Safe | MpSettings defaults + client UI block |
| Thought Patches | Safe* | *Depends on .NET 4.8 GetHashCode stability |
| Battle Log Patches | Safe | Requests identical on all clients |
| Float Menu / Gizmo | Safe | UI-only actions, synced on submit |
| WorldComponent | Safe | Modified only from SyncMethod |
| TalkHistory | Tolerable | Diverges between host/client but not used in sync-critical paths |
| ApiHistory | Tolerable | Intentionally different on host vs client |

Overall assessment: RimTalk v1.1.x has a well-implemented MP architecture. The host-only generation + SyncMethod relay pattern is the correct approach for a mod that integrates non-deterministic external services (LLM APIs) into a deterministic game simulation.
