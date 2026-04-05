# Common Multiplayer Sync Patterns

This document catalogs the recurring patterns used to make RimWorld mod features multiplayer-safe. Each pattern shows the problem, the solution, and concrete code examples.

---

## 1. Syncing Button Clicks (Command_Action Gizmos)

### Problem

Gizmos produce `Command_Action` objects whose `action` delegate runs locally. In MP, clicking a gizmo on one client must replicate the effect on all clients.

### Solution

Extract the action logic into a `[SyncMethod]` that takes only serializable parameters (typically a `Thing` or pawn ID).

```csharp
// BEFORE (singleplayer only)
var cmd = new Command_Action
{
    action = () =>
    {
        pawn.health.AddHediff(HediffDefOf.MyHediff);
    }
};

// AFTER (MP-safe)
var cmd = new Command_Action
{
    action = () => SyncApplyHediff(pawn.thingIDNumber)
};

[SyncMethod]
public static void SyncApplyHediff(int pawnId)
{
    Pawn pawn = Find.CurrentMap.mapPawns.AllPawnsSpawned
        .FirstOrDefault(p => p.thingIDNumber == pawnId);
    if (pawn == null) return;
    pawn.health.AddHediff(HediffDefOf.MyHediff);
}
```

### Alternative: SyncDelegate Registration

When you cannot modify the original gizmo code (e.g., patching another mod), register the delegate directly. You need to find the compiler-generated nested type and method name using a decompiler like ILSpy or dnSpy:

```csharp
// In your MP init:
MP.RegisterSyncDelegate(
    typeof(Pawn_GetGizmos_Patch),
    "<>c__DisplayClass0_0",
    "<Postfix>b__0"
);
```

### RimTalk Example

RimTalk's `PawnGizmoPatch` adds a gizmo that opens a `CustomDialogueWindow`. The window's Send button calls `MultiplayerBridge.SyncCustomDialogue()`:

```csharp
// In CustomDialogueWindow.SendDialogue:
#if MULTIPLAYER
if (MultiplayerBridge.IsMultiplayer)
{
    MultiplayerBridge.SyncCustomDialogue(
        _initiator.thingIDNumber,
        _recipient.thingIDNumber,
        dialogue);
    return;
}
#endif
```

---

## 2. Syncing Dialog / Window Inputs

### Problem

Windows like text input dialogs are local UI. The entered text must be sent to all clients before it can affect game state.

### Solution

The window collects input locally, then calls a `[SyncMethod]` with the input data when the user confirms.

```csharp
public class MyInputWindow : Window
{
    private string _text = "";

    public override void DoWindowContents(Rect inRect)
    {
        _text = Widgets.TextField(textRect, _text);

        if (Widgets.ButtonText(sendRect, "Send"))
        {
            SyncSubmitText(_text);
            Close();
        }
    }

    [SyncMethod]
    public static void SyncSubmitText(string text)
    {
        // Runs on ALL clients
        // ... modify game state with the text
    }
}
```

### Key Principle

The window itself is never synced. Only the **result** of the window interaction is synced via a `[SyncMethod]` call.

---

## 3. Syncing Settings / Field Changes

### Problem

Mod settings changed by sliders, checkboxes, or text fields in the options UI need to be consistent across all clients for any setting that affects game simulation.

### Solution A: SyncField with Watch Pattern

For settings that directly map to fields:

```csharp
public class MyModSettings
{
    [SyncField]
    public float talkInterval = 7f;

    [SyncField]
    public bool isEnabled = true;
}

// In the settings UI drawing code:
[HarmonyPatch(typeof(MySettingsUI), nameof(MySettingsUI.DoWindowContents))]
static class SettingsUI_Patch
{
    static void Prefix()
    {
        if (MP.IsInMultiplayer) MP.WatchBegin();
    }

    static void Postfix()
    {
        if (MP.IsInMultiplayer) MP.WatchEnd();
    }
}
```

### Solution B: Hardcoded Safe Defaults (RimTalk's Approach)

For complex settings that are expensive to sync, use hardcoded deterministic defaults for simulation-affecting code and let the host use local settings for host-only decisions:

```csharp
public static class MpSettings
{
    // Always true in MP -- ensures all clients produce identical behavior
    public static bool ApplyMoodAndSocialEffects =>
        !MultiplayerBridge.IsMultiplayer || true;

    // Host-only settings -- only affect AI generation (host-exclusive)
    public static bool AllowSlavesToTalk => Settings.Get().AllowSlavesToTalk;
}
```

### Solution C: Host Pushes Settings via SyncMethod

```csharp
[SyncMethod]
public static void SyncSettings(float interval, bool enabled)
{
    // Apply on all clients
    _sharedInterval = interval;
    _sharedEnabled = enabled;
}
```

---

## 4. Syncing ITab Interactions

### Problem

Inspector tabs (`ITab`) allow players to interact with selected Things. Changes made in ITabs must replicate.

### Solution

Wrap field modifications with the Watch pattern or use SyncMethods for button actions:

```csharp
[HarmonyPatch(typeof(ITab_MyCustom), nameof(ITab_MyCustom.FillTab))]
static class ITab_MyCustom_Patch
{
    static void Prefix(ITab_MyCustom __instance)
    {
        if (!MP.IsInMultiplayer) return;
        MP.WatchBegin();
        // Watch the selected thing's relevant fields
        var thing = __instance.SelThing;
        if (thing is MyBuilding building)
        {
            MP.Watch(building, nameof(building.outputMode));
            MP.Watch(building, nameof(building.targetCount));
        }
    }

    static void Postfix()
    {
        if (MP.IsInMultiplayer) MP.WatchEnd();
    }
}
```

---

## 5. Syncing Designator Actions

### Problem

Custom Designators (zone painting, marking things) produce game state changes on click.

### Solution

The MP mod already handles most vanilla Designator calls. For custom designators, ensure:

1. The Designator's `DesignateSingleCell` or `DesignateThing` methods are deterministic.
2. If the designator uses custom data, register it:

```csharp
MP.RegisterSyncMethod(typeof(Designator_MyCustom), nameof(Designator_MyCustom.DesignateSingleCell));
```

Or use `SyncContext.MapMouseCell` to replicate the mouse position:

```csharp
var method = MP.RegisterSyncMethod(typeof(Designator_MyCustom), nameof(Designator_MyCustom.Apply));
method.SetContext(SyncContext.MapMouseCell);
```

---

## 6. Syncing FloatMenu Actions

### Problem

Float menu options have `action` delegates that run locally when clicked.

### Solution

Same as gizmos -- extract game-state-affecting logic into a SyncMethod:

```csharp
// BEFORE
result.Add(new FloatMenuOption("Do Thing", delegate
{
    pawn.jobs.TryTakeOrderedJob(JobMaker.MakeJob(myJobDef, target));
}));

// AFTER
result.Add(new FloatMenuOption("Do Thing", delegate
{
    SyncStartJob(pawn.thingIDNumber, target.thingIDNumber);
}));

[SyncMethod]
public static void SyncStartJob(int pawnId, int targetId)
{
    var pawn = FindPawnById(pawnId);
    var target = FindThingById(targetId);
    if (pawn == null || target == null) return;
    pawn.jobs.TryTakeOrderedJob(JobMaker.MakeJob(myJobDef, target));
}
```

### RimTalk Example

RimTalk's `FloatMenuPatch` adds "Chat with" options. The float menu opens a `CustomDialogueWindow`, and the window's Send button calls `SyncCustomDialogue`. The float menu action itself (opening a local window) does not need syncing -- only the resulting dialogue submission does.

---

## 7. Syncing Bill / Recipe Modifications

### Problem

Bills on workbenches have configurable fields (ingredient radius, repeat count, pause conditions). Changes must sync.

### Solution

The MP mod handles vanilla bill fields. For custom bill data:

```csharp
// Register custom fields on your Bill subclass
MP.RegisterSyncField(typeof(Bill_MyCustom), nameof(Bill_MyCustom.customSetting));

// In the bill config UI:
[HarmonyPatch(typeof(Dialog_BillConfig), nameof(Dialog_BillConfig.DoWindowContents))]
static class BillConfigPatch
{
    static void Prefix(Dialog_BillConfig __instance)
    {
        if (!MP.IsInMultiplayer) return;
        MP.WatchBegin();
        if (__instance.bill is Bill_MyCustom custom)
            MP.Watch(custom, nameof(custom.customSetting));
    }

    static void Postfix()
    {
        if (MP.IsInMultiplayer) MP.WatchEnd();
    }
}
```

---

## 8. Syncing Async Results (Non-Deterministic Data Injection)

### Problem

Your mod performs async work (API calls, file I/O, computation) that produces results needed by the game simulation. Different clients cannot independently perform the async work because results would differ.

### Solution: Host-Only Generation + SyncMethod Relay

This is the most important pattern for mods like RimTalk.

```
1. Only the HOST performs the async work
2. Results are queued in a thread-safe collection
3. A frame-based update method (GameComponentUpdate or similar)
   dequeues results and calls a [SyncMethod]
4. The SyncMethod executes on ALL clients, injecting the
   result into game state deterministically
```

```csharp
// Thread-safe queue for results from background thread
private static readonly ConcurrentQueue<MyResult> PendingResults = new();

// Background thread (host only) adds results
Task.Run(async () =>
{
    var result = await MyApiCall();
    PendingResults.Enqueue(result);
});

// Frame update (host only) drains queue into sync method
public void GameComponentUpdate()
{
    if (!IsHost) return;
    if (PendingResults.TryDequeue(out var result))
    {
        SyncApplyResult(result.PawnId, result.Text);
    }
}

// Sync method executes on ALL clients
[SyncMethod]
public static void SyncApplyResult(int pawnId, string text)
{
    // Deterministic game state modification
    var pawn = FindPawnById(pawnId);
    // ... apply result
}
```

### Why GameComponentUpdate?

`GameComponentUpdate()` runs every frame outside the simulation tick. It is NOT deterministic and does NOT affect game state directly. It is the safe place for the host to bridge async results into the deterministic simulation via SyncMethods.

---

## 9. Syncing Caravan / Trade Sessions

### Problem

Caravan formation and trade sessions involve complex multi-step UI flows.

### Solution

The MP mod handles most vanilla trade/caravan flows. For custom trade logic:

```csharp
// Sync the final trade confirmation
[SyncMethod]
public static void SyncConfirmTrade(int traderThingId, int[] itemIds, int[] counts)
{
    // Execute trade on all clients
}
```

---

## 10. Deterministic Iteration Patterns

### Problem

`Dictionary<K,V>`, `HashSet<T>`, and `ConcurrentDictionary<K,V>` do not guarantee iteration order. Different clients may iterate in different orders, causing divergent behavior.

### Solution

Always sort before iterating when iteration order matters for game state:

```csharp
// WRONG -- iteration order may differ between clients
foreach (var pawn in PawnCache.Keys)
{
    // process pawn -- order affects outcomes
}

// CORRECT -- deterministic order
foreach (var pawn in PawnCache.Keys.OrderBy(p => p.thingIDNumber))
{
    // process pawn -- same order on every client
}
```

### RimTalk Example

```csharp
// In DisplayTalk:
foreach (Pawn pawn in Cache.Keys.OrderBy(p => p.thingIDNumber))
{
    // Process in deterministic order
}
```

---

## 11. Deterministic Random Selection

### Problem

Using `System.Random` or `Verse.Rand` in code that runs during ticks can desync if consumed differently across clients.

### Solution

For tick-level code, use `Verse.Rand` (which the MP mod controls). For code that must not affect the main random state, use `Rand.PushState()` / `Rand.PopState()` with a fixed seed:

```csharp
Rand.PushState(42);
try
{
    // Deterministic random operations that don't
    // affect the main game random sequence
    var result = Rand.Range(0, 100);
}
finally
{
    Rand.PopState();
}
```

### RimTalk Example

Cache.InitializePlayerPawn uses this pattern when generating the invisible player pawn, since PawnGenerator consumes large amounts of random state:

```csharp
Rand.PushState(42);
try
{
    _playerPawn = PawnGenerator.GeneratePawn(PawnKindDefOf.Colonist);
}
finally
{
    Rand.PopState();
}
```

---

## 12. Safe UI State Access

### Problem

UI state like `Find.CurrentMap`, `WorldRendererUtility.CurrentWorldRenderMode`, `Find.Selector.SelectedPawns` differs between clients. Using these in tick-level code causes desyncs.

### Solution

Skip UI-dependent checks in multiplayer, or replace them with deterministic alternatives:

```csharp
public bool CanDisplayTalk()
{
#if MULTIPLAYER
    if (MultiplayerBridge.IsMultiplayer)
    {
        // Skip UI-dependent checks
        if (!Pawn.Spawned || Pawn.Dead) return false;
        return TalkInitiationWeight > 0;
    }
#endif
    // Singleplayer: full UI checks
    if (WorldRendererUtility.CurrentWorldRenderMode == WorldRenderMode.Planet)
        return false;
    if (Find.CurrentMap == null || Pawn.Map != Find.CurrentMap)
        return false;
    // ...
}
```

---

## Summary of Patterns

| Pattern | When to Use | Key Mechanism |
|---|---|---|
| SyncMethod | Button actions, state changes | `[SyncMethod]` attribute |
| SyncField + Watch | Slider/checkbox changes | `MP.WatchBegin/End` |
| SyncDelegate | Lambda/anonymous actions | `MP.RegisterSyncDelegate` |
| SyncWorker | Custom types in sync params | `[SyncWorker]` attribute |
| Host-Only + Relay | Async/non-deterministic work | `ConcurrentQueue` + `[SyncMethod]` |
| Deterministic Iteration | Collection processing | `.OrderBy(x => x.stableId)` |
| Rand Push/Pop | Isolated random operations | `Rand.PushState(seed)` |
| Safe Defaults | Settings affecting simulation | Hardcoded MP defaults |
