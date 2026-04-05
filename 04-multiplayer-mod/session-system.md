# RimWorld Multiplayer Session System

> Reference for the session management system in rwmt/Multiplayer.
> Covers game sessions (trading, caravans, rituals), dialog handling, and sync requirements.

## Overview

The Multiplayer mod has two distinct concepts both called "session":

1. **MultiplayerSession** -- The network session managing the overall multiplayer connection (covered in `architecture.md`).
2. **Game Sessions** -- In-game activities that require synchronized state across players (trading, caravan forming, rituals, etc.). This document covers these.

Game sessions are managed by `SessionManager` and inherit from the `Session` base class in the Multiplayer API.

## What Are Game Sessions?

A game session represents an in-game activity that:
- Requires synchronized state across all clients
- May need to pause the game (or specific maps in async time)
- Presents blocking UI (dialogs/windows) to players
- Must survive game saves/loads (optionally)

**Examples of built-in sessions:**
| Session Class | Purpose |
|---------------|---------|
| `CaravanFormingSession` | Caravan formation dialog |
| `CaravanSplittingSession` | Splitting a caravan |
| `TransporterLoadingSession` | Loading transport pods |
| `TradingSession` | Trading with visitors/caravans |
| `RitualSession` | Ideology rituals |
| `PsychicRitualSession` | Anomaly psychic rituals |
| `GrowthMomentSession` | Biotech growth moments |
| `GravshipTravelSession` | Gravship travel (Anomaly) |
| `MapPortalSession` | Map portal interactions |
| `PauseLockSession` | Force-pause sessions |

## Session Class Hierarchy

```
Session (abstract base)
  ├── ExposableSession (persistent, saved to disk)
  │     ├── CaravanFormingSession
  │     ├── TransporterLoadingSession
  │     ├── TradingSession
  │     └── ...
  ├── SemiPersistentSession (survives reloads, not saved)
  │     └── ...
  └── (plain Session - reset on reload)
        └── PauseLockSession
```

### Additional Interfaces

```
ITickingSession         -- Sessions that need per-tick updates
ISessionWithTransferables -- Sessions with item transfer UI
ISessionWithCreationRestrictions -- Sessions that conflict with each other
ISwitchToMap            -- Sessions that can switch the camera to a map
```

## Session Base Class

```csharp
public abstract class Session
{
    // Unique ID assigned by SessionManager
    public int SessionId { get; set; }

    // Must the session survive a join? Return false to remove
    public virtual bool IsSessionValid => true;

    // Constructor receives the map (or null for global)
    protected Session(Map map) { }

    // Called after adding to active sessions
    public virtual void PostAddSession() { }

    // Called after removing from active sessions
    public virtual void PostRemoveSession() { }

    // The map this session belongs to (null for global)
    public abstract Map Map { get; }

    // Should this session force-pause the game?
    public abstract bool IsCurrentlyPausing(Map map);

    // Menu option shown in colonist bar when session is active
    public abstract FloatMenuOption GetBlockingWindowOptions(
        ColonistBar.Entry entry);

    // Helper to switch camera to a map or world view
    protected static void SwitchToMapOrWorld(Map map);
}
```

## ExposableSession

Sessions that persist across saves/loads:

```csharp
public abstract class ExposableSession : Session, IExposable
{
    protected ExposableSession(Map map) : base(map) { }

    // Override to save/load session data
    // IMPORTANT: Call base.ExposeData() to handle SessionId
    public virtual void ExposeData()
    {
        Scribe_Values.Look(ref sessionId, "sessionId");
    }
}
```

**Usage:**

```csharp
public class MyTradingSession : ExposableSession
{
    private Map map;
    private List<Thing> goods;
    private int traderId;

    public MyTradingSession(Map map) : base(map)
    {
        this.map = map;
    }

    public override Map Map => map;

    public override bool IsCurrentlyPausing(Map map) => true;

    public override FloatMenuOption GetBlockingWindowOptions(
        ColonistBar.Entry entry)
    {
        return new FloatMenuOption("Open Trade", () =>
        {
            SwitchToMapOrWorld(map);
            Find.WindowStack.Add(new MyTradeWindow(this));
        });
    }

    public override void ExposeData()
    {
        base.ExposeData();  // Save SessionId
        Scribe_References.Look(ref map, "map");
        Scribe_Values.Look(ref traderId, "traderId");
        Scribe_Collections.Look(ref goods, "goods", LookMode.Reference);
    }
}
```

## SemiPersistentSession

Sessions that survive reloads but are NOT saved to disk:

```csharp
public abstract class SemiPersistentSession : Session
{
    protected SemiPersistentSession(Map map) : base(map) { }
}
```

Use this for sessions that need to survive a multiplayer rejoin but don't need to persist across game restarts.

## ITickingSession

Sessions that need per-tick updates:

```csharp
public interface ITickingSession
{
    void Tick();
}
```

**Example:** A ritual session that needs to advance its progress each tick.

## ISessionWithTransferables

Sessions dealing with item transfers (trading, caravan loading):

```csharp
public interface ISessionWithTransferables
{
    // Retrieve a transferable by the Thing's ID
    Transferable GetTransferableByThingId(int thingId);

    // Called when a transferable's count changes
    void Notify_CountChanged(Transferable tr);
}
```

**Critical usage pattern:**

```csharp
// When drawing the transferable UI, you MUST set the session context
public override void DoWindowContents(Rect rect)
{
    try
    {
        MP.SetCurrentSessionWithTransferables(mySession);
        DrawTransferablesList();
    }
    finally
    {
        MP.SetCurrentSessionWithTransferables(null);
    }
}
```

The Multiplayer mod uses this context to intercept transferable count changes and sync them via `MpTransferableReference`.

## ISessionWithCreationRestrictions

Prevents conflicting sessions from running simultaneously:

```csharp
public interface ISessionWithCreationRestrictions
{
    // Return true if this session can coexist with 'other'
    bool CanExistWith(Session other);
}
```

**Example:** You can't form two caravans from the same map simultaneously.

```csharp
public class MySession : ExposableSession, ISessionWithCreationRestrictions
{
    public bool CanExistWith(Session other)
    {
        // Only one session of this type per map
        if (other is MySession otherSession && otherSession.Map == Map)
            return false;
        return true;
    }
}
```

## SessionManager

The `SessionManager` manages active sessions per-map (local) or globally (world):

```csharp
public class SessionManager : ISessionManager
{
    // All active sessions
    public IReadOnlyList<Session> AllSessions { get; }
    public IReadOnlyList<ExposableSession> ExposableSessions { get; }
    public IReadOnlyList<SemiPersistentSession> SemiPersistentSessions { get; }
    public IReadOnlyList<ITickingSession> TickingSessions { get; }

    public bool AnySessionActive { get; }
    public Map Map { get; }

    // Add a new session (checks for conflicts)
    public bool AddSession(Session session);

    // Get existing session or add new (returns conflicting if exists)
    public Session GetOrAddSessionAnyConflict(Session session);
    public T GetOrAddSession<T>(T session) where T : Session;

    // Remove a session
    public bool RemoveSession(Session session);

    // Query sessions
    public T GetFirstOfType<T>() where T : Session;
    public T GetFirstWithId<T>(int id) where T : Session;
    public Session GetFirstWithId(int id);

    // Check if any session is pausing
    public bool IsAnySessionCurrentlyPausing(Map map);
}
```

### Accessing SessionManagers

```csharp
// Global (world) session manager
ISessionManager globalManager = MP.GetGlobalSessionManager();

// Local (map) session manager
ISessionManager mapManager = MP.GetLocalSessionManager(myMap);

// Check if any session is active
if (mapManager.AnySessionActive)
{
    var trading = mapManager.GetFirstOfType<TradingSession>();
    if (trading != null)
        Log.Message("Trading session active");
}
```

### Session Lifecycle

```
1. Create session instance
   var session = new MySession(map);

2. Add to manager
   bool success = mapManager.AddSession(session);
   // Returns false if conflicting session exists

3. Session is active
   - IsCurrentlyPausing() checked each tick
   - GetBlockingWindowOptions() called for UI
   - Tick() called if ITickingSession
   - ExposeData() called on save/load if ExposableSession

4. Remove session when done
   mapManager.RemoveSession(session);
   // PostRemoveSession() called
```

### Session ID Assignment

When a session is added, it receives a unique ID:

```csharp
private void AddSessionNoCheck(Session session)
{
    session.SessionId = UniqueIDsManager.GetNextID(
        ref Multiplayer.GameComp.nextSessionId);
    session.PostAddSession();
}
```

This ID is used for syncing session references across clients.

## Caravan Forming Session (Case Study)

The caravan forming system demonstrates the full session pattern:

### Architecture

```
CaravanFormingSession (ExposableSession + ISessionWithTransferables)
  │
  ├── Manages state: transferables, reform flag, map reference
  ├── Contains [SyncMethod] actions for UI interactions
  │
  └── CaravanFormingProxy (Dialog_FormCaravan subclass)
        ├── Extends vanilla dialog class
        ├── Redirects all actions to the session
        ├── Sets MP.SetCurrentSessionWithTransferables
        └── Updates UI when session state changes (uiDirty flag)
```

### Flow

1. Player initiates caravan forming.
2. `CaravanFormingSession` is created and added to `SessionManager`.
3. Session creates `CaravanFormingProxy` dialog for the player.
4. Player interacts with the dialog (add items, pawns, etc.).
5. UI actions are intercepted by Harmony patches in `CaravanFormingPatches`.
6. Patches forward actions to `[SyncMethod]` methods on the session.
7. Sync methods execute on ALL clients, updating session state.
8. Session sets `uiDirty = true`, causing all proxies to refresh.
9. When complete, session is removed from `SessionManager`.

### Key Patterns

**Proxy Dialog Pattern:**
```csharp
// The proxy extends the vanilla dialog but redirects to session
public class CaravanFormingProxy : Dialog_FormCaravan
{
    private CaravanFormingSession session;

    public override void DoWindowContents(Rect rect)
    {
        try
        {
            MP.SetCurrentSessionWithTransferables(session);
            base.DoWindowContents(rect);
        }
        finally
        {
            MP.SetCurrentSessionWithTransferables(null);
        }
    }
}
```

**Synced Session Methods:**
```csharp
public class CaravanFormingSession : ExposableSession,
    ISessionWithTransferables
{
    [SyncMethod]
    public void AddItem(Thing thing, int count) { ... }

    [SyncMethod]
    public void RemoveItem(Thing thing) { ... }

    [SyncMethod]
    public void Confirm() { ... }

    [SyncMethod]
    public void Cancel() { ... }
}
```

**MpTransferableReference:**
```csharp
// Safely refers to transferables across the network
public class MpTransferableReference
{
    public int thingId;    // Thing.thingIDNumber
    public int sessionId;  // Session.SessionId

    // Resolves to actual Transferable via session
    public Transferable Resolve()
    {
        var session = FindSession(sessionId);
        return session.GetTransferableByThingId(thingId);
    }
}
```

## Dialog/Window Handling in MP

### Problem

In single-player, dialogs directly modify game state. In multiplayer, every state change must be synced. The mod uses several patterns to handle this.

### Pattern 1: Proxy Dialogs

Create a wrapper dialog that intercepts UI actions and routes them through sync methods:

```csharp
public class MyDialogProxy : Dialog_MyVanillaDialog
{
    private MySession session;

    public MyDialogProxy(MySession session) : base(session.GetData())
    {
        this.session = session;
    }

    // Override button actions to use synced methods
    protected override void OnConfirm()
    {
        session.SyncedConfirm();  // [SyncMethod] on session
    }
}
```

### Pattern 2: Persistent Dialogs

The mod includes `PersistentDialogs` support for dialogs that need to persist across ticks:

```csharp
// From PersistentDialogs.cs
// Registers dialog types that should be managed by the session system
```

### Pattern 3: Sync Dialog Node Trees

For dialog trees (conversation/choice UIs):

```csharp
// Register the method that creates the dialog
MP.RegisterSyncDialogNodeTree(typeof(MyClass), "ShowChoiceDialog");

// Player choices in the dialog tree are automatically synced
```

### Pattern 4: Patching Dialog Actions

Use Harmony patches to intercept dialog button clicks:

```csharp
[HarmonyPatch(typeof(Dialog_Trade), "DoTradeAction")]
public static class TradeAction_Patch
{
    public static bool Prefix(Dialog_Trade __instance)
    {
        if (!MP.IsInMultiplayer) return true;

        // Redirect to synced session method
        var session = FindTradeSession(__instance);
        session.SyncedDoTrade();
        return false;  // Skip original
    }
}
```

## Creating a Custom Session

### Step-by-Step Guide

1. **Define the session class:**

```csharp
public class MyCustomSession : ExposableSession,
    ISessionWithCreationRestrictions, ITickingSession
{
    private Map map;
    private int progress;
    private bool complete;

    // Required constructor
    public MyCustomSession(Map map) : base(map)
    {
        this.map = map;
    }

    public override Map Map => map;

    public override bool IsCurrentlyPausing(Map map)
    {
        // Pause while session is active
        return !complete;
    }

    public override FloatMenuOption GetBlockingWindowOptions(
        ColonistBar.Entry entry)
    {
        return new FloatMenuOption("View Progress", () =>
        {
            SwitchToMapOrWorld(map);
            Find.WindowStack.Add(new MyProgressWindow(this));
        });
    }

    public bool CanExistWith(Session other)
    {
        return !(other is MyCustomSession s && s.Map == Map);
    }

    public void Tick()
    {
        progress++;
        if (progress >= 100)
        {
            complete = true;
            map.MpComp().sessionManager.RemoveSession(this);
        }
    }

    [SyncMethod]
    public void Cancel()
    {
        map.MpComp().sessionManager.RemoveSession(this);
    }

    [SyncMethod]
    public void Boost()
    {
        progress += 10;
    }

    public override void ExposeData()
    {
        base.ExposeData();
        Scribe_References.Look(ref map, "map");
        Scribe_Values.Look(ref progress, "progress");
        Scribe_Values.Look(ref complete, "complete");
    }
}
```

2. **Create the session when needed:**

```csharp
[SyncMethod]
public void StartCustomSession()
{
    var manager = map.MpComp().sessionManager;
    var session = new MyCustomSession(map);

    if (manager.AddSession(session))
    {
        // Session started successfully
        Find.WindowStack.Add(new MyProgressWindow(session));
    }
    else
    {
        Messages.Message("Session already active",
            MessageTypeDefOf.RejectInput);
    }
}
```

3. **Register sync methods:**

```csharp
[StaticConstructorOnStartup]
public static class MPCompat
{
    static MPCompat()
    {
        if (!MP.enabled) return;
        MP.RegisterAll();  // Picks up [SyncMethod] on session class
    }
}
```

## Session and AsyncTime Interaction

When async time is enabled (different maps at different speeds), sessions interact with the time system:

```csharp
// From AsyncTimeComp.TickRateMultiplier
public float TickRateMultiplier(TimeSpeed speed)
{
    // Check if any session is pausing this map
    var enforcePause =
        comp.sessionManager.IsAnySessionCurrentlyPausing(map) ||
        Multiplayer.WorldComp.sessionManager
            .IsAnySessionCurrentlyPausing(map);

    if (enforcePause)
        return 0f;  // Force pause

    // Normal speed calculation...
}
```

**Key behaviors:**
- Local (map) sessions pause only their map
- Global (world) sessions are checked against each map AND the world
- `IsCurrentlyPausing(map)` receives the current map or `null` for world-level checks
- Sessions can selectively pause based on map context

## Sources

- [MultiplayerAPI Sessions Source](https://github.com/rwmt/MultiplayerAPI/tree/master/Source/API/Sessions)
- [rwmt/Multiplayer Persistent Sessions](https://github.com/rwmt/Multiplayer/tree/master/Source/Client/Persistent)
- [Caravan Forming (DeepWiki)](https://deepwiki.com/rwmt/Multiplayer/7.2-caravan-forming)
- [rwmt/Multiplayer Session Directory](https://github.com/rwmt/Multiplayer/tree/master/Source/Client/Session)
