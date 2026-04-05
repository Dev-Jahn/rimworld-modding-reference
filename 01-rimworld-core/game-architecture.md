# RimWorld Game Architecture

## Unity Engine Integration

RimWorld is built on the Unity engine (currently Unity 2019 LTS for RimWorld 1.4+). However, RimWorld uses Unity primarily as a rendering and input layer, implementing most of its game logic in a custom C# framework rather than relying on Unity's typical component-based `GameObject` patterns.

### MonoBehaviour Lifecycle

RimWorld uses a minimal number of `MonoBehaviour` subclasses. The two primary ones are:

- **`Root_Entry`** -- attached to the Entry scene (main menu)
- **`Root_Play`** -- attached to the Play scene (in-game)

Both inherit from the abstract `Root` class, which itself extends `MonoBehaviour`. The standard Unity lifecycle methods (`Start`, `Update`, `OnGUI`) are overridden in `Root` and its subclasses to drive the entire game.

```
MonoBehaviour
  └── Root (abstract)
        ├── Root_Entry   (Entry scene -- main menu)
        └── Root_Play    (Play scene -- gameplay)
```

### Root Class Structure

The abstract `Root` class serves as the bridge between Unity and RimWorld's custom systems:

```csharp
public abstract class Root : MonoBehaviour
{
    // Static state
    private static bool globalInitDone;
    private static bool prefsApplied;
    protected static bool checkedAutostartSaveFile;
    protected bool destroyed;

    // Core subsystems
    public SoundRoot soundRoot;
    public UIRoot uiRoot;

    // Unity lifecycle hooks
    public virtual void Start() { ... }
    public virtual void Update() { ... }
    public void OnGUI() { ... }
    public static void Shutdown() { ... }
}
```

**`Start()`** -- Called once by Unity when the scene loads. Sets culture to `InvariantCulture`, queues long events for data loading via `PlayDataLoader`, and initializes the UI root (`UIRoot_Entry` or `UIRoot_Play`).

**`Update()`** -- Called every Unity frame. Handles resolution changes, real-time tracking, long event processing, sound updates, memory tracking, and frame-rate regulation. All per-frame updates funnel through here.

**`OnGUI()`** -- Called by Unity for GUI rendering. Manages UI scaling, GUI depth, screen fading overlays, and delegates to the appropriate `UIRoot`.

**`CheckGlobalInit()`** -- One-time static initialization including Steam setup, command-line argument parsing, frame rate configuration, and preferences application.

**`Shutdown()`** -- Cleans up Steam, deletes temp files, terminates the application.

## Scene Management

RimWorld uses exactly two Unity scenes:

### Entry Scene

- Loaded at application startup
- Contains `Root_Entry` MonoBehaviour
- Creates `UIRoot_Entry` for menu rendering
- Hosts the main menu, mod configuration, scenario selection
- Triggers `PlayDataLoader.LoadAllPlayData()` to initialize game data

### Play Scene

- Loaded when starting or loading a game
- Contains `Root_Play` MonoBehaviour
- Creates `UIRoot_Play` for in-game UI
- Drives the game simulation loop via `TickManager`
- Handles map rendering, colonist controls, world view

### Scene Transition

When a game starts or loads, Unity transitions from Entry to Play scene:

```
Root_Entry.Start()
  → PlayDataLoader.LoadAllPlayData()
  → User clicks "New Colony" or "Load"
  → Application.LoadLevel("Play")
  → Root_Play.Start()
  → Game.InitNewGame() or Game.LoadGame()
```

## Game Initialization Sequence

The complete startup sequence from application launch to main menu:

### Phase 1: Unity Bootstrap

1. Unity loads the Entry scene
2. `Root_Entry.Start()` is called
3. `Root.CheckGlobalInit()` runs once:
   - Copy Unity data paths
   - Initialize Steam manager
   - Log command-line arguments
   - Set target frame rate
   - Apply preferences
4. Culture set to `CultureInfo.InvariantCulture`

### Phase 2: Play Data Loading (`PlayDataLoader.DoPlayLoad`)

This is the critical initialization sequence, invoked via `LongEventHandler`:

```
1.  GraphicDatabase.Clear()
2.  LoadedModManager.LoadAllActiveMods()
    - Loads mod metadata (About.xml)
    - Loads mod assemblies (DLLs)
    - Mod constructors run (classes inheriting from Mod)
    - Harmony patches applied at this stage
3.  LanguageDatabase.InitAllMetadata()
4.  Copy all Defs from mods into DefDatabases
5.  DirectXmlCrossRefLoader.ResolveAllWantedCrossReferences(FailMode.Silent)
6.  Early DefOf field binding (DefOfHelper.RebindAllDefOfs)
7.  Early language data injection
8.  Generate implied Defs (pre-resolve)
9.  DirectXmlCrossRefLoader.ResolveAllWantedCrossReferences(FailMode.LogErrors)
10. Final DefOf field binding
11. Reset utility systems (~25 systems):
    - PawnWeaponGenerator, PawnApparelGenerator
    - RestUtility, TravelingTransportPods, TunnelHiveSpawner
    - PlayerKnowledgeDatabase, etc.
12. DefDatabase<T>.ResolveAllReferences() for each Def type
13. Generate implied Defs (post-resolve)
14. Finalize BuildingProperties
15. Dev mode: error checking (optional)
16. Initialize keyboard preferences (KeyPrefs.Init)
17. Assign short hashes for defs
18. Load backstory database
19. Final language injection
20. [StaticConstructorOnStartup] classes initialized
```

### Phase 3: Main Menu

After `DoPlayLoad` completes, the main menu is displayed. The player can:

- Start a new game (`Game.InitNewGame()`)
- Load a save (`Game.LoadGame()`)
- Configure mods (triggers restart + re-initialization)

### Key Mod Initialization Hooks

| Hook | When | Use Case |
|------|------|----------|
| `Mod` constructor | Step 2 (during mod loading) | Settings UI, early setup; Defs not yet available |
| Harmony patches | Step 2 (during assembly load) | Must be applied in `Mod` constructor or static constructor |
| `[DefOf]` classes | Step 6/10 | Auto-populated with Def references |
| `[StaticConstructorOnStartup]` | Step 20 (after all Defs loaded) | Load textures, materials; modify Defs; main-thread work |
| `GameComponent.StartedNewGame()` | When game starts | Per-game initialization |
| `GameComponent.LoadedGame()` | When save loaded | Post-load initialization |
| `MapComponent.FinalizeInit()` | Map ready | Per-map initialization |

## Core Singleton Classes

RimWorld uses a hierarchy of static accessor classes to provide global access to game state. Understanding these is essential for modding.

### `Current` Class

Provides access to the active game instance:

```csharp
// Primary accessor
Current.Game            // The active Game instance (null at main menu)
Current.Game.World      // The world
Current.Game.Maps       // List of active maps
Current.Game.CurrentMap // The currently viewed map

// Other
Current.Root            // The active Root MonoBehaviour
Current.ProgramState    // Entry, Playing, or MapInitializing
Current.CreatingWorld   // True during world generation
```

### `Find` Class

A convenience facade providing direct access to frequently-used managers. Delegates to `Current.Game`, `Current.Game.CurrentMap`, and `Current.Game.World`:

```csharp
// Game-level managers
Find.TickManager         // Game timing
Find.Storyteller         // AI storyteller
Find.ResearchManager     // Research progress
Find.LetterStack         // Notification letters
Find.PlaySettings        // Auto-rebuild, auto-home-area, etc.
Find.Scenario            // Active scenario
Find.StoryWatcher        // Story event tracking
Find.History             // Game history / statistics
Find.SignalManager       // Signal dispatch system
Find.UniqueIDsManager    // Unique ID generation

// World-level managers
Find.World               // The World instance
Find.WorldGrid           // World tile grid
Find.WorldObjects        // Settlements, caravans, sites
Find.FactionManager      // All factions
Find.WorldPathFinder     // World-level pathfinding

// Map-level managers (current map)
Find.CurrentMap          // Active map
Find.MapUI               // Map UI state
Find.Selector            // Selected things
Find.DesignatorManager   // Active designator
Find.CameraDriver        // Camera control
Find.WeatherManager      // Current map weather

// UI
Find.UIRoot              // UI root
Find.WindowStack         // Open windows
Find.MainTabsRoot        // Bottom menu tabs
```

### `Game` Class

The central game state container, holding all persistent game data:

```csharp
public class Game : IExposeData
{
    // Core state
    public GameInfo info;
    public GameRules rules;
    public Scenario scenarioInt;
    public GameInitData initData;

    // World and maps
    private World worldInt;
    private List<Map> maps;
    private sbyte currentMapIndex;

    // Managers
    public TickManager tickManager;
    public PlaySettings playSettings;
    public Storyteller storyteller;
    public StoryWatcher storyWatcher;
    public ResearchManager researchManager;
    public LetterStack letterStack;
    public GameEnder gameEnder;
    public History history;
    public TaleManager taleManager;
    public PlayLog playLog;
    public BattleLog battleLog;
    public Autosaver autosaver;
    public DateNotifier dateNotifier;
    public SignalManager signalManager;
    public UniqueIDsManager uniqueIDsManager;
    public Tutor tutor;

    // Databases
    public OutfitDatabase outfitDatabase;
    public DrugPolicyDatabase drugPolicyDatabase;
    public FoodRestrictionDatabase foodRestrictionDatabase;

    // Extensibility
    public List<GameComponent> components;

    // Key methods
    public void InitNewGame();
    public void LoadGame();
    public void UpdatePlay();     // Called every frame during gameplay
    public void ExposeData();     // Save/load
    public T GetComponent<T>();   // Access GameComponents
    public void FinalizeInit();
}
```

### `Root_Play` vs `Root_Entry`

```csharp
// Root_Entry (menu scene)
public class Root_Entry : Root
{
    public override void Start()
    {
        base.Start();
        // Initialize Entry-specific UI
        uiRoot = new UIRoot_Entry();
    }
    public override void Update()
    {
        base.Update();
        // No game tick -- just UI updates
    }
}

// Root_Play (game scene)
public class Root_Play : Root
{
    public override void Start()
    {
        base.Start();
        uiRoot = new UIRoot_Play();
    }
    public override void Update()
    {
        base.Update();
        // Drives the main game loop:
        // Current.Game.UpdatePlay()
        //   → TickManager.TickManagerUpdate()
        //     → DoSingleTick() (one or more times per frame)
    }
}
```

## Game Loop Architecture

The main game loop runs inside `Root_Play.Update()`, called every Unity frame:

```
Unity Frame
  └── Root_Play.Update()
        ├── Base.Update()  (resolution, long events, sound, memory)
        └── Game.UpdatePlay()
              ├── TickManager.TickManagerUpdate()
              │     ├── Calculate ticks needed this frame
              │     └── for each tick needed:
              │           └── DoSingleTick()
              │                 ├── tickListNormal.Tick()    (every tick)
              │                 ├── tickListRare.Tick()      (every 250 ticks)
              │                 ├── tickListLong.Tick()      (every 2000 ticks)
              │                 ├── World.WorldTick()
              │                 ├── Map.MapPreTick()  (for each map)
              │                 ├── Map.MapPostTick() (for each map)
              │                 ├── Storyteller.StorytellerTick()
              │                 ├── History.HistoryTick()
              │                 └── ... other system ticks
              ├── World.WorldUpdate()    (rendering, not simulation)
              ├── Map.MapUpdate()        (rendering, camera, overlays)
              └── MusicManagerPlay.MusicUpdate()
```

### Frame vs Tick Distinction

- **Frame**: One call to `Update()`. Rate depends on hardware (typically 60 FPS).
- **Tick**: One simulation step. Multiple ticks can occur per frame at higher game speeds.

At Normal speed (1x), the game targets 60 ticks per second, roughly matching the frame rate. At Fast speed (3x), approximately 3 ticks occur per frame.

## ProgramState Enum

Tracks the current phase of the application:

```csharp
public enum ProgramState
{
    Entry,             // At main menu
    MapInitializing,   // Loading/generating a map
    Playing            // In-game
}
```

Access via `Current.ProgramState`. Important for guards in Harmony patches and component code that must only run during specific phases.

## LongEventHandler

RimWorld's mechanism for running blocking operations (loading, world generation) while displaying a progress screen:

```csharp
// Queue a long event
LongEventHandler.QueueLongEvent(() => {
    // Heavy work here (runs on background thread or main thread)
}, "LoadingMessage", doAsynchronously: true, exceptionHandler: null);

// Queue with scene change
LongEventHandler.QueueLongEvent(() => {
    // Post-scene-change work
}, "Play", "LoadingLongEvent", doAsynchronously: false);
```

Long events are processed in `Root.Update()` each frame, displaying loading screens and progress bars while work completes.

## Threading Model

RimWorld is fundamentally **single-threaded** for its game simulation:

- All tick processing runs on the main thread
- All Unity API calls (rendering, input, UI) must be on the main thread
- `[StaticConstructorOnStartup]` classes are loaded on the main thread (required for textures, materials)
- Mods should not use background threads for game state modification

The main exception is `LongEventHandler`, which can run loading operations asynchronously, and mods that carefully manage thread safety for I/O operations (like RimTalk's API calls).

## Key Namespaces

| Namespace | Contents |
|-----------|----------|
| `Verse` | Core engine: `Thing`, `Map`, `Def`, `Scribe`, `Root`, `Find`, `Current`, `TickManager` |
| `RimWorld` | Game-specific: `Pawn`, `Storyteller`, `WorkGiver`, `Bill`, `Recipe`, stats, needs |
| `RimWorld.Planet` | World map: `World`, `WorldGrid`, `WorldObject`, `Settlement`, `Caravan` |
| `RimWorld.QuestGen` | Quest generation system |
| `UnityEngine` | Unity types (used sparingly in mod code) |
