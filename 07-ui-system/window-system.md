# Window System

RimWorld's window system is built on Unity's IMGUI (Immediate Mode GUI) and provides a layered, managed approach to displaying UI panels. All windows derive from `Verse.Window` and are managed by a central `WindowStack`.

## Window Class Hierarchy

```
Window (abstract, Verse)
 +-- Dialog_MessageBox
 +-- Dialog_NodeTree
 +-- Dialog_DebugSettingsMenu
 +-- EditWindow
 |    +-- EditWindow_Log
 +-- MainTabWindow (RimWorld)
 |    +-- MainTabWindow_Architect
 |    +-- MainTabWindow_Research
 |    +-- MainTabWindow_Work
 |    +-- MainTabWindow_Inspect
 +-- Page (RimWorld)
 |    +-- Page_SelectScenario
 |    +-- Page_ConfigureStartingPawns
 +-- Dialog_BillConfig
 +-- Dialog_Options
 +-- (your custom windows)
```

## Window Lifecycle

Windows follow a well-defined lifecycle managed by the `WindowStack`:

```
Constructor
  -> PreOpen()          // called before window appears
  -> PostOpen()         // called after window is added to stack
  -> [DoWindowContents() called every frame]
  -> [WindowUpdate() called every frame]
  -> PreClose()         // called before removal from stack
  -> PostClose()        // called after removal from stack
```

### Lifecycle Methods

| Method | When Called | Typical Use |
|---|---|---|
| `PreOpen()` | Before added to `WindowStack` | Initialize data, validate state, notify designator/selector |
| `PostOpen()` | After added to stack | Play `soundAppear`, start ambient sound sustainers |
| `DoWindowContents(Rect inRect)` | Every frame (abstract) | Draw all UI content; this is where your UI logic lives |
| `WindowUpdate()` | Every frame | Non-GUI updates (e.g., camera movement, world interaction) |
| `ExtraOnGUI()` | Every frame, outside main window rect | Draw outside-window overlays (tooltips, highlights) |
| `PreClose()` | Before window is removed | Cleanup, save state |
| `PostClose()` | After window is removed | Play `soundClose`, stop ambient sustainers |
| `Close(bool doCloseSound)` | Programmatic close trigger | Removes window from stack |

### Input Event Methods

| Method | Trigger | Default Behavior |
|---|---|---|
| `OnAcceptKeyPressed()` | Enter/Return key | Calls `Close()` if `closeOnAccept` is true |
| `OnCancelKeyPressed()` | Escape key | Calls `Close()` if `closeOnCancel` is true |

## Window Properties and Fields

### Display and Behavior Properties

```csharp
// Set these in your constructor or as property overrides:

public WindowLayer layer = WindowLayer.Dialog;     // Rendering layer
public string optionalTitle;                        // Title bar text

public bool doCloseX = false;                       // Show X button in top-right
public bool doCloseButton = false;                  // Show "Close" button at bottom
public bool closeOnAccept = true;                   // Close on Enter key
public bool closeOnCancel = true;                   // Close on Escape key
public bool closeOnClickedOutside = false;          // Close when clicking outside

public bool forcePause = false;                     // Pause game while open
public bool preventCameraMotion = false;            // Lock camera movement
public bool absorbInputAroundWindow = false;        // Block clicks outside window
public bool onlyOneOfTypeAllowed = true;            // Only one instance per type

public bool resizeable = false;                     // Allow user resizing
public bool draggable = false;                      // Allow user dragging

public bool silenceAmbientSound = false;            // Mute ambient audio

public float shadowAlpha = 1f;                      // Background shadow darkness
```

### Sound Properties

```csharp
public SoundDef soundAppear = SoundDefOf.DialogBoxAppear;
public SoundDef soundClose = SoundDefOf.Click;
public SoundDef soundAmbient = null;
```

### Sizing

```csharp
// Override this property to set your window's initial dimensions:
public virtual Vector2 InitialSize => new Vector2(500f, 500f);

// The current window rectangle (position + size), set by SetInitialSizeAndPosition():
public Rect windowRect;

// Standard margin used for insets:
public const float StandardMargin = 18f;

// Close button height:
public const float CloseButSize = 36f;
```

### `SetInitialSizeAndPosition()`

By default, `SetInitialSizeAndPosition()` centers the window on screen:

```csharp
public virtual void SetInitialSizeAndPosition()
{
    windowRect = new Rect(
        (UI.screenWidth - InitialSize.x) / 2f,
        (UI.screenHeight - InitialSize.y) / 2f,
        InitialSize.x,
        InitialSize.y
    );
    windowRect = windowRect.Rounded();
}
```

Override this to position windows at specific locations (e.g., bottom-anchored tabs).

## WindowLayer Enum

The `WindowLayer` enum determines render order and input priority:

| Value | Purpose |
|---|---|
| `WindowLayer.GameUI` | In-game HUD elements (lowest layer) |
| `WindowLayer.SubSuper` | Mid-layer for sub-windows |
| `WindowLayer.Super` | High-priority overlays |
| `WindowLayer.Dialog` | Standard dialog windows (default) |

Higher layers render on top of lower ones and receive input first.

## WindowStack

The `WindowStack` manages all active windows. Access it via `Find.WindowStack`.

### Key Methods

```csharp
// Add a new window
Find.WindowStack.Add(new MyCustomWindow());

// Check if a window type is open
bool isOpen = Find.WindowStack.IsOpen<MyCustomWindow>();
bool isOpen = Find.WindowStack.IsOpen(typeof(MyCustomWindow));

// Get a reference to an open window
MyCustomWindow win = Find.WindowStack.WindowOfType<MyCustomWindow>();

// Remove a window
Find.WindowStack.TryRemove(typeof(MyCustomWindow));
Find.WindowStack.TryRemove(windowInstance);

// Query properties
int count = Find.WindowStack.Count;
IEnumerable<Window> allWindows = Find.WindowStack.Windows;
bool isPaused = Find.WindowStack.WindowsForcePause;
bool cameraLocked = Find.WindowStack.WindowsPreventCameraMotion;
bool inputBlocked = Find.WindowStack.MouseObscuredNow;
bool hasDialogs = Find.WindowStack.NonImmediateDialogWindowOpen;

// Get window at screen position
Window win = Find.WindowStack.GetWindowAt(screenPosition);

// Check if a window receives input (not obscured by higher windows)
bool getsInput = Find.WindowStack.GetsInput(windowInstance);
```

### Immediate Windows

For temporary, single-frame windows (used internally for overlays):

```csharp
Find.WindowStack.ImmediateWindow(
    id: 123456,
    screenRect: new Rect(100, 100, 300, 200),
    layer: WindowLayer.Dialog,
    doWindowFunc: () => {
        // Draw content here
    },
    doBackground: true,
    absorbInputAroundWindow: false
);
```

## Custom Window Implementation

### Minimal Window

```csharp
using UnityEngine;
using Verse;

public class MySimpleWindow : Window
{
    public MySimpleWindow()
    {
        doCloseX = true;
        draggable = true;
        absorbInputAroundWindow = false;
        preventCameraMotion = false;
    }

    public override Vector2 InitialSize => new Vector2(400f, 300f);

    public override void DoWindowContents(Rect inRect)
    {
        Text.Font = GameFont.Medium;
        Widgets.Label(new Rect(0f, 0f, inRect.width, 40f), "My Window Title");

        Text.Font = GameFont.Small;
        Widgets.Label(new Rect(0f, 50f, inRect.width, 25f), "Hello from my custom window!");

        if (Widgets.ButtonText(new Rect(0f, inRect.height - 35f, 120f, 35f), "OK"))
        {
            Close();
        }
    }
}
```

### Full-Featured Window

```csharp
using System.Collections.Generic;
using UnityEngine;
using Verse;
using RimWorld;

public class PawnInfoWindow : Window
{
    private readonly Pawn pawn;
    private Vector2 scrollPosition;
    private float scrollViewHeight;

    public PawnInfoWindow(Pawn pawn)
    {
        this.pawn = pawn;

        // Window behavior
        doCloseX = true;
        doCloseButton = true;
        closeOnCancel = true;
        closeOnAccept = false;
        draggable = true;
        resizeable = true;

        // Game integration
        forcePause = false;
        absorbInputAroundWindow = false;
        preventCameraMotion = false;

        // Only allow one instance
        onlyOneOfTypeAllowed = true;

        // Sound
        soundAppear = SoundDefOf.DialogBoxAppear;
        soundClose = SoundDefOf.Click;

        // Optional title bar
        optionalTitle = "Pawn Info";
    }

    public override Vector2 InitialSize => new Vector2(500f, 600f);

    public override void PreOpen()
    {
        base.PreOpen();
        // Initialize data before window appears
    }

    public override void PostOpen()
    {
        base.PostOpen();
        // Window is now visible and on the stack
    }

    public override void DoWindowContents(Rect inRect)
    {
        // Title
        Text.Font = GameFont.Medium;
        Widgets.Label(new Rect(0f, 0f, inRect.width, 40f), pawn.LabelCap);
        Text.Font = GameFont.Small;

        // Scrollable content area
        float contentY = 50f;
        Rect outRect = new Rect(0f, contentY, inRect.width, inRect.height - contentY - 60f);
        Rect viewRect = new Rect(0f, 0f, outRect.width - 16f, scrollViewHeight);

        Widgets.BeginScrollView(outRect, ref scrollPosition, viewRect);

        float curY = 0f;
        DrawPawnStats(viewRect.width, ref curY);
        DrawSkills(viewRect.width, ref curY);
        DrawTraits(viewRect.width, ref curY);

        scrollViewHeight = curY;
        Widgets.EndScrollView();
    }

    private void DrawPawnStats(float width, ref float curY)
    {
        // Section header
        Text.Font = GameFont.Medium;
        Widgets.Label(new Rect(0f, curY, width, 30f), "Stats");
        curY += 35f;
        Text.Font = GameFont.Small;

        // Health
        string healthLabel = $"Health: {pawn.health.summaryHealth.SummaryHealthPercent:P0}";
        Widgets.Label(new Rect(0f, curY, width, 22f), healthLabel);
        curY += 24f;

        // Mood
        if (pawn.needs?.mood != null)
        {
            string moodLabel = $"Mood: {pawn.needs.mood.CurLevelPercentage:P0}";
            Widgets.Label(new Rect(0f, curY, width, 22f), moodLabel);
            curY += 24f;
        }

        curY += 10f;
    }

    private void DrawSkills(float width, ref float curY)
    {
        Text.Font = GameFont.Medium;
        Widgets.Label(new Rect(0f, curY, width, 30f), "Skills");
        curY += 35f;
        Text.Font = GameFont.Small;

        if (pawn.skills != null)
        {
            foreach (SkillRecord skill in pawn.skills.skills)
            {
                Rect rowRect = new Rect(0f, curY, width, 22f);

                // Highlight on hover
                Widgets.DrawHighlightIfMouseover(rowRect);

                // Skill name and level
                Widgets.Label(new Rect(0f, curY, width * 0.5f, 22f), skill.def.LabelCap);
                Widgets.Label(new Rect(width * 0.5f, curY, width * 0.2f, 22f),
                    skill.Level.ToString());

                // Skill bar
                Rect barRect = new Rect(width * 0.7f, curY + 4f, width * 0.28f, 14f);
                Widgets.FillableBar(barRect, skill.Level / 20f);

                // Tooltip
                TooltipHandler.TipRegion(rowRect,
                    new TipSignal($"{skill.def.description}\nXP: {skill.xpSinceLastLevel:F0}"));

                curY += 24f;
            }
        }
        curY += 10f;
    }

    private void DrawTraits(float width, ref float curY)
    {
        Text.Font = GameFont.Medium;
        Widgets.Label(new Rect(0f, curY, width, 30f), "Traits");
        curY += 35f;
        Text.Font = GameFont.Small;

        if (pawn.story?.traits != null)
        {
            foreach (Trait trait in pawn.story.traits.allTraits)
            {
                Widgets.Label(new Rect(10f, curY, width - 10f, 22f), trait.LabelCap);
                curY += 24f;
            }
        }
    }

    public override void WindowUpdate()
    {
        base.WindowUpdate();
        // Called every frame, for non-GUI updates
    }

    public override void PreClose()
    {
        base.PreClose();
        // Save state before closing
    }

    public override void PostClose()
    {
        base.PostClose();
        // Final cleanup after removal from stack
    }

    // Override to prevent closing on Enter key
    public override void OnAcceptKeyPressed()
    {
        // Do nothing - don't close on Enter
    }
}
```

### Opening a Window

```csharp
// From a Harmony patch, gizmo, float menu, etc.:
Find.WindowStack.Add(new PawnInfoWindow(selectedPawn));

// Toggle pattern: close if already open, otherwise open
if (Find.WindowStack.IsOpen<PawnInfoWindow>())
{
    Find.WindowStack.TryRemove(typeof(PawnInfoWindow));
}
else
{
    Find.WindowStack.Add(new PawnInfoWindow(selectedPawn));
}
```

## Dialog Classes

RimWorld provides several built-in dialog classes for common patterns.

### Dialog_MessageBox

A general-purpose message dialog with up to three buttons.

```csharp
// Simple confirmation
Find.WindowStack.Add(new Dialog_MessageBox(
    text: "Are you sure you want to proceed?",
    buttonAText: "Yes",
    buttonAAction: () => { DoSomething(); },
    buttonBText: "No",
    title: "Confirmation"
));

// Destructive action confirmation (button A shown in red)
Find.WindowStack.Add(new Dialog_MessageBox(
    text: "This will delete all saved data.",
    buttonAText: "Delete",
    buttonAAction: () => { DeleteData(); },
    buttonADestructive: true,
    buttonBText: "Cancel",
    title: "Warning"
));

// Static factory for common confirmation pattern
Find.WindowStack.Add(Dialog_MessageBox.CreateConfirmation(
    text: "Proceed with this action?",
    confirmedAct: () => { DoAction(); },
    destructive: false,
    title: "Confirm"
));
```

**Key properties of Dialog_MessageBox:**
- `InitialSize`: 640x460
- `forcePause = true`
- `absorbInputAroundWindow = true`
- `interactionDelay`: Optional delay (in seconds) before button A becomes clickable

### Dialog_NodeTree

Used for multi-choice dialogue trees with branching options:

```csharp
DiaNode rootNode = new DiaNode("Welcome, traveler. What brings you here?");

DiaOption tradeOption = new DiaOption("I wish to trade.");
tradeOption.action = () => { OpenTradeScreen(); };
tradeOption.resolveTree = true;
rootNode.options.Add(tradeOption);

DiaOption infoOption = new DiaOption("Tell me about this place.");
DiaNode infoNode = new DiaNode("This settlement was founded 50 years ago...");
infoNode.options.Add(new DiaOption("Interesting.") { resolveTree = true });
infoOption.link = infoNode;
rootNode.options.Add(infoOption);

DiaOption leaveOption = new DiaOption("Goodbye.");
leaveOption.resolveTree = true;
rootNode.options.Add(leaveOption);

Find.WindowStack.Add(new Dialog_NodeTree(rootNode, delayInteractivity: true));
```

### FloatMenu

Context menus displayed near the cursor (commonly used for right-click menus):

```csharp
List<FloatMenuOption> options = new List<FloatMenuOption>();

options.Add(new FloatMenuOption("Option A", () => { DoOptionA(); }));
options.Add(new FloatMenuOption("Option B", () => { DoOptionB(); }));
options.Add(new FloatMenuOption(
    label: "Disabled Option",
    action: null,   // null action = grayed out
    extraPartWidth: 0f
));

Find.WindowStack.Add(new FloatMenu(options));
```

## Modal vs Non-Modal Windows

| Property | Modal Window | Non-Modal Window |
|---|---|---|
| `absorbInputAroundWindow` | `true` | `false` |
| `forcePause` | `true` | `false` |
| `preventCameraMotion` | `true` | `false` |
| `closeOnClickedOutside` | Often `true` | `false` |
| Use Case | Settings, confirmations | Info panels, overlays |

**Example modal window:**
```csharp
public ModalSettingsWindow()
{
    doCloseX = true;
    doCloseButton = true;
    forcePause = true;
    absorbInputAroundWindow = true;
    closeOnClickedOutside = true;
}
```

**Example non-modal window:**
```csharp
public FloatingInfoPanel()
{
    doCloseX = true;
    draggable = true;
    absorbInputAroundWindow = false;
    preventCameraMotion = false;
    forcePause = false;
    layer = WindowLayer.GameUI;
}
```

## WindowOnGUI Rendering Pipeline

The internal `WindowOnGUI()` method (called by `WindowStack`) handles the full rendering pipeline each frame:

1. Resolve screen-space window rect
2. Draw shadow around window (based on `shadowAlpha`)
3. Draw window background
4. Handle window dragging and resizing
5. Apply margin insets
6. Call `DoWindowContents(inRect)` with the inset rect
7. Handle close button rendering
8. Handle close X button rendering
9. Process input events (accept/cancel keys)
10. Handle resize dragger rendering

You never call `WindowOnGUI()` directly -- the `WindowStack` invokes it automatically.

## Common Patterns

### Singleton Window Toggle

```csharp
public static void ToggleWindow()
{
    if (Find.WindowStack.IsOpen<MyWindow>())
    {
        Find.WindowStack.TryRemove(typeof(MyWindow));
    }
    else
    {
        Find.WindowStack.Add(new MyWindow());
    }
}
```

### Window with Tabs

```csharp
private enum Tab { General, Advanced, About }
private Tab currentTab = Tab.General;

public override void DoWindowContents(Rect inRect)
{
    // Draw tab buttons
    List<TabRecord> tabs = new List<TabRecord>
    {
        new TabRecord("General", () => currentTab = Tab.General, currentTab == Tab.General),
        new TabRecord("Advanced", () => currentTab = Tab.Advanced, currentTab == Tab.Advanced),
        new TabRecord("About", () => currentTab = Tab.About, currentTab == Tab.About)
    };
    TabDrawer.DrawTabs(new Rect(0f, 32f, inRect.width, inRect.height - 32f), tabs);

    // Draw content based on selected tab
    Rect contentRect = new Rect(0f, 45f, inRect.width, inRect.height - 45f);
    switch (currentTab)
    {
        case Tab.General:
            DrawGeneralTab(contentRect);
            break;
        case Tab.Advanced:
            DrawAdvancedTab(contentRect);
            break;
        case Tab.About:
            DrawAboutTab(contentRect);
            break;
    }
}
```

### Resizable Window with Minimum Size

```csharp
public override Vector2 InitialSize => new Vector2(600f, 400f);

public MyResizableWindow()
{
    resizeable = true;
    draggable = true;
    doCloseX = true;
}

public override void SetInitialSizeAndPosition()
{
    base.SetInitialSizeAndPosition();
    // Enforce minimum size
    windowRect.width = Mathf.Max(windowRect.width, 400f);
    windowRect.height = Mathf.Max(windowRect.height, 300f);
}
```

## See Also

- [Widgets and Drawing](widgets-drawing.md) -- Drawing UI controls inside windows
- [Mod Settings UI](mod-settings-ui.md) -- Settings windows via Mod class
- [Inspector Tabs](inspector-tabs.md) -- Tabs in the inspect pane
