# Case Studies: Real Multiplayer Compatibility Implementations

This document examines real-world examples of mods that achieved multiplayer compatibility, the specific patterns they used, and the problems they solved. Special attention is given to mods with characteristics similar to RimTalk (async operations, complex UI, API calls, custom state management).

---

## 1. Vanilla Expanded Framework (VEF)

**Source**: [rwmt/Multiplayer-Compatibility VanillaExpandedFramework.cs](https://github.com/rwmt/Multiplayer-Compatibility)

The Vanilla Expanded Framework is one of the most complex compatibility patches in the project, covering dozens of subsystems. Key patterns extracted:

### Ability System Sync

The VEF ability system allows pawns to use custom abilities via gizmos. The compatibility patch syncs:

```csharp
// Sync ability activation with map-aware target transformation
MP.RegisterSyncMethod(typeof(Ability), nameof(Ability.StartAbilityJob))
    .TransformArgument(0, Serializer.SimpleReader(
        () => new GlobalTargetInfo[0],
        (SyncWorker sync, ref GlobalTargetInfo[] targets) => { ... }));

// Sync ability autocast toggle
MP.RegisterSyncField(typeof(Ability), "autoCast");
```

**Lesson**: When syncing methods that take complex parameters (arrays of targets), you may need custom argument transformers to properly serialize/deserialize them.

### Process System (Item Processing)

VEF adds an item processing system (e.g., fermentation). Multiple operations needed syncing:

```csharp
MP.RegisterSyncMethod(typeof(Process), nameof(Process.ResetProcess));
MP.RegisterSyncMethod(typeof(ProcessStack), nameof(ProcessStack.AddProcess));
MP.RegisterSyncMethod(typeof(ProcessStack), nameof(ProcessStack.Delete));
MP.RegisterSyncMethod(typeof(ProcessStack), nameof(ProcessStack.Reorder));
```

Each of these methods modifies game state via UI interaction. The SyncWorker for Process objects needed to walk the parent chain to find the owning Thing:

```csharp
[SyncWorker]
static void SyncProcess(SyncWorker sync, ref Process process)
{
    if (sync.isWriting)
    {
        sync.Write(process.parent.parent);  // Thing owning the CompProcess
        sync.Write(process.parent.processes.IndexOf(process));
    }
    else
    {
        Thing thing = sync.Read<Thing>();
        int index = sync.Read<int>();
        process = thing.TryGetComp<CompProcess>().processStack.processes[index];
    }
}
```

**Lesson**: SyncWorkers for objects embedded in component hierarchies need to serialize the path to the object (parent Thing + index) rather than the object itself.

### MVCF Verb Management

The Multi-Verb Combat Framework needs to sync verb toggling and switching:

```csharp
MP.RegisterSyncMethod(typeof(ManagedVerb), nameof(ManagedVerb.Toggle));
MP.RegisterSyncMethod(typeof(VerbComp_Switch), nameof(VerbComp_Switch.Enable));
```

The SyncWorker navigates from the Pawn to the VerbManager to the specific ManagedVerb:

```csharp
[SyncWorker]
static void SyncManagedVerb(SyncWorker sync, ref ManagedVerb verb)
{
    if (sync.isWriting)
    {
        sync.Write(verb.manager.Pawn);
        sync.Write(verb.manager.AllVerbs.IndexOf(verb));
    }
    else
    {
        Pawn pawn = sync.Read<Pawn>();
        int index = sync.Read<int>();
        verb = VerbManager.GetFor(pawn).AllVerbs[index];
    }
}
```

**Lesson**: Any custom object graph needs a deterministic path from a known sync-able root (usually a `Thing` or `Pawn`) to the target object.

### Hiring Dialog

The VEF hiring system has a dialog with sliders and faction selection:

```csharp
MP.RegisterSyncField(typeof(Dialog_Hire), "daysAmount");
MP.RegisterSyncField(typeof(Dialog_Hire), "curFaction");
```

**Lesson**: Dialog fields that affect game outcomes must be synced. Use SyncField for simple values modified by UI controls.

---

## 2. Allow Tool

**Pattern**: Designator Sync

Allow Tool adds custom designators (allow/forbid all, strip, haul urgently, etc.). Each designator action must run on all clients:

```csharp
// Each custom designator's action method is synced
MP.RegisterSyncMethod(typeof(Designator_AllowAll), nameof(Designator_AllowAll.DesignateAll));
MP.RegisterSyncMethod(typeof(Designator_StripMine), nameof(Designator_StripMine.DesignateCell));
```

**Lesson**: Custom designators need their action methods explicitly synced. The MP mod handles vanilla designators but not modded ones.

---

## 3. Deep Storage

**Pattern**: ITab Field Sync + Bill Modification

Deep Storage adds custom storage buildings with ITabs that control storage behavior:

```csharp
// Sync the storage priority and filter changes
MP.RegisterSyncField(typeof(CompDeepStorage), nameof(CompDeepStorage.maxNumberStacks));
MP.RegisterSyncField(typeof(CompDeepStorage), nameof(CompDeepStorage.minTimeStoredTicks));

// Watch pattern in ITab
[HarmonyPatch(typeof(ITab_DeepStorage), "FillTab")]
static class ITab_Patch
{
    static void Prefix(ITab_DeepStorage __instance)
    {
        if (!MP.IsInMultiplayer) return;
        MP.WatchBegin();
        var comp = __instance.SelThing.GetComp<CompDeepStorage>();
        MP.Watch(comp, nameof(comp.maxNumberStacks));
        MP.Watch(comp, nameof(comp.minTimeStoredTicks));
    }

    static void Postfix()
    {
        if (MP.IsInMultiplayer) MP.WatchEnd();
    }
}
```

**Lesson**: ITab interactions need Watch wrapping. The Watch pattern captures the "before" value on WatchBegin and detects changes on WatchEnd, then syncs the delta.

---

## 4. Gastronomy (Restaurant Mod)

**Source**: [notfood/RimWorld-Multiplayer-Compatibility Gastronomy.cs](https://github.com/notfood/RimWorld-Multiplayer-Compatibility)

**Pattern**: Complex Window Sync + Order System

Gastronomy has a restaurant management window where players configure menus, assign waiters, and manage orders. The compatibility patch syncs:

```csharp
// Menu item toggling
MP.RegisterSyncMethod(typeof(RestaurantMenu), nameof(RestaurantMenu.ToggleItem));

// Waiter assignment
MP.RegisterSyncMethod(typeof(RestaurantController), nameof(RestaurantController.AssignWaiter));

// Order confirmation
MP.RegisterSyncMethod(typeof(DiningSpot), nameof(DiningSpot.ConfirmOrder));
```

**Lesson**: Multi-step workflows (configure menu -> assign staff -> take orders -> serve) need each state transition synced individually.

---

## 5. Simple Sidearms

**Pattern**: Weapon Switching Sync

Simple Sidearms allows pawns to carry and switch between multiple weapons:

```csharp
// Sync weapon switch actions from the gizmo
MP.RegisterSyncDelegate(
    typeof(Gizmo_SidearmsList),
    "<>c__DisplayClass12_0",
    "<GetGizmo>b__3"
);

// Sync the "set primary weapon" action
MP.RegisterSyncMethod(typeof(CompSidearmMemory), nameof(CompSidearmMemory.SetPrimary));
```

**Lesson**: Gizmo interactions that trigger weapon changes need SyncDelegate registration. The compiler-generated lambda names must be found via decompilation.

---

## 6. Smart Speed

**Pattern**: Time Control Sync

Smart Speed adds additional game speed options. Since time control affects all clients:

```csharp
// The MP mod already controls time, but Smart Speed's custom speeds need registration
MP.RegisterSyncMethod(typeof(SmartSpeedController), nameof(SmartSpeedController.SetSpeed));
```

**Lesson**: Anything affecting `TickManager` speed or time flow is critical for MP and must be explicitly synced.

---

## 7. Blueprints

**Pattern**: Blueprint Creation Sync

The Blueprints mod lets players save and place building blueprints. Placing a blueprint creates multiple Things:

```csharp
// Sync the blueprint placement action
MP.RegisterSyncMethod(typeof(BlueprintController), nameof(BlueprintController.Place))
    .SetContext(SyncContext.MapMouseCell);  // Need mouse position
```

**Lesson**: Actions that depend on where the player clicked on the map need `SyncContext.MapMouseCell` to replicate the mouse position.

---

## 8. Character Editor

**Pattern**: Pawn Modification Sync

Character Editor allows editing pawn attributes. Every edit must sync:

```csharp
// Sync trait modifications
MP.RegisterSyncMethod(typeof(PawnEditor), nameof(PawnEditor.AddTrait));
MP.RegisterSyncMethod(typeof(PawnEditor), nameof(PawnEditor.RemoveTrait));

// Sync skill changes
MP.RegisterSyncMethod(typeof(PawnEditor), nameof(PawnEditor.SetSkillLevel));
```

**Lesson**: Any pawn modification (traits, skills, appearance, name) must go through SyncMethods.

---

## 9. Patterns from Mods with Async Operations

While no widely-known mod does quite what RimTalk does (real-time LLM API calls), several mods deal with similar patterns of non-deterministic input:

### RimLink (File Synchronization)

RimLink syncs mod files between multiplayer clients. It handles the async file transfer by:
- Having only the host initiate file operations
- Queuing results for sync delivery
- Using SyncMethods to apply file data on all clients

### Mods with HTTP API Calls

Several lesser-known mods integrate external APIs (weather APIs, statistics tracking). The universal pattern is:
1. Only the host makes API calls
2. Results are queued in a thread-safe collection
3. A non-tick update method dequeues and calls a SyncMethod
4. The SyncMethod applies the result deterministically on all clients

### Mods with Random Events / Custom Storyteller

Custom storytellers and random event mods face similar challenges -- they generate non-deterministic outcomes that must be applied consistently. The pattern is:
- Run the event generation logic on the host only
- Package the event description as serializable data (event type ID, target pawn IDs, parameters)
- Sync the event application via SyncMethod

---

## 10. Patterns Extracted: Universal Compatibility Principles

### Principle 1: Separate Concerns

Every compatibility implementation follows this separation:
- **UI Layer** (local only) -- Renders windows, handles input, collects user intent
- **Sync Layer** (SyncMethod/SyncField) -- Bridges intent to deterministic execution
- **Logic Layer** (all clients) -- Deterministic state modification

### Principle 2: Minimal Sync Surface

Successful patches sync the minimum necessary data:
- NOT the entire window state
- NOT the full object graph
- Just the specific values or actions that affect game state

### Principle 3: Idempotent SyncMethods

SyncMethods should be safe to call even if the expected state no longer exists:

```csharp
[SyncMethod]
public static void SyncDoAction(int pawnId)
{
    Pawn pawn = FindPawnById(pawnId);
    if (pawn == null) return;  // Pawn died/despawned between send and execute
    // ... safe to proceed
}
```

### Principle 4: Prefer IDs Over References

Pass `thingIDNumber` (int) rather than `Thing` references when possible. IDs are cheap to serialize, stable across ticks, and easy to resolve on the receiving end.

### Principle 5: Test All UI Paths

Every clickable button, slider, toggle, dropdown, and text input that can affect game state must be either:
- Synced (SyncMethod/SyncField/SyncDelegate)
- Blocked in MP (`if (MP.IsInMultiplayer) return;`)
- Restricted to host only

Unsynced UI interactions are the number one cause of desync in modded multiplayer.

---

## Relevance to RimTalk

RimTalk's architecture maps to these patterns:

| RimTalk Component | Closest Case Study | Pattern Used |
|---|---|---|
| Custom Dialogue Window | Gastronomy (complex window) | Window input -> SyncMethod |
| Chat Gizmo | Simple Sidearms (gizmo action) | Gizmo -> SyncDelegate/SyncMethod |
| AI Generation (async) | RimLink (async file ops) | Host-only async + SyncMethod relay |
| Persona Editor | Character Editor (pawn edits) | Edit fields -> SyncMethod |
| Settings | Deep Storage (ITab fields) | MpSettings safe defaults |
| Cache (ConcurrentDictionary) | VEF (component state) | Deterministic iteration order |
| Float Menu | Gastronomy (menu options) | FloatMenu action -> SyncMethod |

---

## References

- [Multiplayer-Compatibility Source](https://github.com/rwmt/Multiplayer-Compatibility)
- [notfood/RimWorld-Multiplayer-Compatibility](https://github.com/notfood/RimWorld-Multiplayer-Compatibility)
- [Multiplayer API Wiki](https://github.com/rwmt/MultiplayerAPI/wiki/)
