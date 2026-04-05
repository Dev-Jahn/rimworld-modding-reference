# Inspector Tabs

Inspector tabs (ITabs) are the tabs that appear in the bottom-left inspect pane when a thing is selected. Built-in examples include Health, Needs, Social, Gear, and Bills. Custom ITabs let mods add their own tabs to any selectable object.

## Architecture Overview

```
InspectTabBase (abstract, Verse)
 +-- ITab (abstract, RimWorld)
 |    +-- ITab_Pawn_Health
 |    +-- ITab_Pawn_Needs
 |    +-- ITab_Pawn_Social
 |    +-- ITab_Pawn_Character
 |    +-- ITab_Pawn_Gear
 |    +-- ITab_Pawn_Log
 |    +-- ITab_Bills
 |    +-- ITab_Storage
 |    +-- ITab_Art
 |    +-- ITab_ContentsBase
 |    +-- (your custom ITabs)

MainTabWindow (abstract, RimWorld) : Window
 +-- MainTabWindow_Architect
 +-- MainTabWindow_Work
 +-- MainTabWindow_Restrict
 +-- MainTabWindow_Research
 +-- MainTabWindow_Inspect
 +-- (your custom MainTabWindows)
```

## InspectTabBase

The abstract base class for all inspector tabs.

### Fields

```csharp
public abstract class InspectTabBase
{
    public string labelKey;              // Translation key for tab label
    protected Vector2 size;              // Tab content area dimensions
    public string tutorTag;              // Tutorial system tag
}
```

### Properties

```csharp
// Position of the top of the inspect pane (for tab placement)
protected abstract float PaneTopY { get; }

// Whether the tab is currently valid (pane still open, etc.)
protected abstract bool StillValid { get; }

// Whether the tab should be visible (override to hide conditionally)
public virtual bool IsVisible => true;

// The clickable tab rectangle (computed from size and PaneTopY)
protected Rect TabRect { get; }
```

### Methods

```csharp
// Draw the tab's clickable header and content panel
public void DoTabGUI();

// Draw the tab content (your main override point)
protected abstract void FillTab();

// Close the tab
public abstract void CloseTab();

// Optional lifecycle hooks
public virtual void ExtraOnGUI() { }           // Additional GUI outside main tab
public virtual void UpdateSize() { }           // Recalculate dimensions
public virtual void OnOpen() { }               // Called when tab opens
public virtual void TabTick() { }              // Called each tick while open
public virtual void TabUpdate() { }            // Called each frame while open
```

## ITab

`ITab` extends `InspectTabBase` with concrete implementations for the inspect pane context. This is the class your custom tabs should extend.

### Properties

```csharp
public abstract class ITab : InspectTabBase
{
    // The currently selected object
    protected object SelObject { get; }

    // The selected Thing (cast from SelObject)
    protected Thing SelThing { get; }

    // The selected Pawn (cast from SelThing, may be null)
    protected Pawn SelPawn { get; }

    // Reference to the parent inspect pane
    protected IInspectPane InspectPane { get; }
}
```

### CloseTab Implementation

```csharp
public override void CloseTab()
{
    InspectPane.CloseOpenTab();
    SoundDefOf.TabClose.PlayOneShotOnCamera();
}
```

## Creating a Custom ITab

Building a custom ITab requires three steps:

### Step 1: Create the ITab Class

```csharp
using UnityEngine;
using Verse;
using RimWorld;

namespace MyMod
{
    public class ITab_CustomInfo : ITab
    {
        // Define tab content size
        private static readonly Vector2 TabSize = new Vector2(400f, 300f);

        public ITab_CustomInfo()
        {
            // Set the tab label (uses translation key)
            labelKey = "MyMod.ITab.CustomInfo";

            // Set content area size (plus margin for padding)
            size = TabSize + new Vector2(17f, 17f);
        }

        // Control when the tab appears
        public override bool IsVisible
        {
            get
            {
                // Only show for buildings with our comp
                return SelThing?.TryGetComp<CompMyFeature>() != null;
            }
        }

        // Draw tab content
        protected override void FillTab()
        {
            Rect rect = new Rect(0f, 0f, TabSize.x, TabSize.y).ContractedBy(10f);
            CustomInfoCardUtility.DrawCard(rect, SelThing);
        }

        // Optional: update size dynamically
        public override void UpdateSize()
        {
            base.UpdateSize();
            // Could adjust size based on content
        }

        // Optional: called each frame while tab is open
        public override void TabUpdate()
        {
            base.TabUpdate();
        }
    }
}
```

### Step 2: Create a Card Utility Class

Separating drawing logic into a utility class is the standard pattern:

```csharp
using UnityEngine;
using Verse;
using RimWorld;

namespace MyMod
{
    public static class CustomInfoCardUtility
    {
        public static readonly Vector2 CardSize = new Vector2(400f, 300f);

        public static void DrawCard(Rect rect, Thing thing)
        {
            GUI.BeginGroup(rect);

            float curY = 0f;
            float width = rect.width;

            // Title
            Text.Font = GameFont.Medium;
            Widgets.Label(new Rect(0f, curY, width, 30f), thing.LabelCapNoCount);
            curY += 35f;
            Text.Font = GameFont.Small;

            // Description
            string desc = thing.DescriptionFlavor;
            float descHeight = Text.CalcHeight(desc, width);
            Widgets.Label(new Rect(0f, curY, width, descHeight), desc);
            curY += descHeight + 10f;

            // Stats section
            Widgets.ListSeparator(ref curY, width, "Stats");

            CompMyFeature comp = thing.TryGetComp<CompMyFeature>();
            if (comp != null)
            {
                DrawStatRow(width, ref curY, "Power Output", comp.PowerOutput.ToString("F1"));
                DrawStatRow(width, ref curY, "Efficiency", comp.Efficiency.ToStringPercent());
                DrawStatRow(width, ref curY, "Status", comp.IsActive ? "Active" : "Inactive");
            }

            // Action button
            curY += 10f;
            if (Widgets.ButtonText(new Rect(0f, curY, 120f, 30f), "Recalibrate"))
            {
                comp?.Recalibrate();
            }

            GUI.EndGroup();
        }

        private static void DrawStatRow(float width, ref float curY, string label, string value)
        {
            Rect rowRect = new Rect(0f, curY, width, 22f);
            Widgets.DrawHighlightIfMouseover(rowRect);

            Widgets.Label(new Rect(0f, curY, width * 0.5f, 22f), label);

            Text.Anchor = TextAnchor.UpperRight;
            Widgets.Label(new Rect(width * 0.5f, curY, width * 0.5f, 22f), value);
            Text.Anchor = TextAnchor.UpperLeft;

            curY += 24f;
        }
    }
}
```

### Step 3: Register in XML

Add the ITab to your ThingDef's `inspectorTabs`:

```xml
<ThingDef ParentName="BuildingBase">
    <defName>MyPoweredDevice</defName>
    <label>powered device</label>
    <thingClass>MyMod.MyPoweredDevice</thingClass>
    <!-- ... other def fields ... -->
    <inspectorTabs>
        <li>MyMod.ITab_CustomInfo</li>
    </inspectorTabs>
    <comps>
        <li Class="MyMod.CompProperties_MyFeature">
            <!-- comp properties -->
        </li>
    </comps>
</ThingDef>
```

**Critical:** Without the `<inspectorTabs>` XML entry, your ITab class exists but will never be displayed for any Thing.

### Adding ITabs to Existing ThingDefs

Use an XML patch to add your tab to vanilla or other mod Things:

```xml
<Patch>
    <Operation Class="PatchOperationAdd">
        <xpath>/Defs/ThingDef[defName="SimpleResearchBench"]/inspectorTabs</xpath>
        <value>
            <li>MyMod.ITab_CustomInfo</li>
        </value>
    </Operation>
</Patch>
```

Or add via Harmony if you need conditional logic:

```csharp
[HarmonyPatch(typeof(Thing), nameof(Thing.GetInspectTabs))]
public static class Thing_GetInspectTabs_Patch
{
    // ... patch to inject tabs dynamically
}
```

## Built-In ITabs Reference

| Class | Label | Shows On | Purpose |
|---|---|---|---|
| `ITab_Pawn_Health` | Health | Pawns | Health conditions, injuries, surgery |
| `ITab_Pawn_Needs` | Needs | Pawns | Need bars (food, rest, joy, etc.) |
| `ITab_Pawn_Character` | Character | Pawns | Backstory, traits, incapabilities |
| `ITab_Pawn_Social` | Social | Pawns | Relationships, opinions |
| `ITab_Pawn_Gear` | Gear | Pawns | Equipment and inventory |
| `ITab_Pawn_Log` | Log | Pawns | Combat and interaction log |
| `ITab_Bills` | Bills | Production buildings | Crafting bill management |
| `ITab_Storage` | Storage | Storage buildings/zones | Allowed items filter |
| `ITab_Art` | Art | Art objects | Art description and quality |
| `ITab_ContentsBase` | Contents | Containers | Items held inside |
| `ITab_Pawn_Training` | Training | Animals | Training designations |
| `ITab_TransporterContents` | Contents | Transport pods | Cargo manifest |

## ITab with ScrollView

For tabs with variable-length content:

```csharp
public class ITab_Log : ITab
{
    private Vector2 scrollPosition;
    private float scrollViewHeight;

    public ITab_Log()
    {
        labelKey = "MyMod.ITab.Log";
        size = new Vector2(400f, 350f);
    }

    protected override void FillTab()
    {
        Rect outRect = new Rect(10f, 10f, size.x - 20f, size.y - 20f);
        Rect viewRect = new Rect(0f, 0f, outRect.width - 16f, scrollViewHeight);

        Widgets.BeginScrollView(outRect, ref scrollPosition, viewRect);

        float curY = 0f;
        List<string> logEntries = GetLogEntries(SelThing);

        foreach (string entry in logEntries)
        {
            float entryHeight = Text.CalcHeight(entry, viewRect.width);
            Rect entryRect = new Rect(0f, curY, viewRect.width, entryHeight);

            Widgets.DrawHighlightIfMouseover(entryRect);
            Widgets.Label(entryRect, entry);

            curY += entryHeight + 4f;
        }

        scrollViewHeight = curY;
        Widgets.EndScrollView();
    }
}
```

## Dynamic Tab Sizing

Override `UpdateSize()` to adjust the tab size based on content:

```csharp
public override void UpdateSize()
{
    base.UpdateSize();

    CompMyFeature comp = SelThing?.TryGetComp<CompMyFeature>();
    if (comp != null)
    {
        int itemCount = comp.Items.Count;
        float contentHeight = 50f + (itemCount * 28f);
        size = new Vector2(400f, Mathf.Clamp(contentHeight, 150f, 500f));
    }
}
```

## MainTabWindow System

MainTabWindows are the bottom bar buttons (Architect, Work, Restrict, etc.). They extend `Window` and are defined via `MainButtonDef`.

### MainTabWindow Base Class

```csharp
public abstract class MainTabWindow : Window
{
    public MainButtonDef def;

    // Default window size
    public virtual Vector2 RequestedTabSize => new Vector2(1010f, 684f);

    // Anchor side (Left or Right)
    public virtual MainTabWindowAnchor Anchor => MainTabWindowAnchor.Left;

    // Constructor sets appropriate defaults
    public MainTabWindow()
    {
        layer = WindowLayer.GameUI;
        soundAppear = null;
        soundClose = SoundDefOf.TabClose;
        doCloseButton = false;
        doCloseX = false;
        preventCameraMotion = false;
    }

    // Positions window at screen bottom, anchored left or right
    public override void SetInitialSizeAndPosition()
    {
        windowRect = new Rect(
            Anchor == MainTabWindowAnchor.Left ? 0f : UI.screenWidth - InitialSize.x,
            UI.screenHeight - 35f - InitialSize.y,
            InitialSize.x,
            InitialSize.y
        );
        // Clamp to screen bounds
        windowRect.width = Mathf.Min(windowRect.width, UI.screenWidth);
        windowRect.height = Mathf.Min(windowRect.height, UI.screenHeight - 35f);
    }
}
```

### Custom MainTabWindow

```csharp
using UnityEngine;
using Verse;
using RimWorld;

namespace MyMod
{
    public class MainTabWindow_MyPanel : MainTabWindow
    {
        private Vector2 scrollPosition;
        private float scrollViewHeight;

        public override Vector2 RequestedTabSize => new Vector2(600f, 400f);

        public override void DoWindowContents(Rect inRect)
        {
            base.DoWindowContents(inRect);

            Text.Font = GameFont.Medium;
            Widgets.Label(new Rect(0f, 0f, inRect.width, 35f), "My Custom Panel");
            Text.Font = GameFont.Small;

            Rect contentRect = new Rect(0f, 40f, inRect.width, inRect.height - 40f);
            DrawContent(contentRect);
        }

        private void DrawContent(Rect rect)
        {
            Rect outRect = rect;
            Rect viewRect = new Rect(0f, 0f, outRect.width - 16f, scrollViewHeight);

            Widgets.BeginScrollView(outRect, ref scrollPosition, viewRect);

            float curY = 0f;
            foreach (Pawn pawn in Find.CurrentMap.mapPawns.FreeColonists)
            {
                Rect rowRect = new Rect(0f, curY, viewRect.width, 28f);
                if (curY % 56 < 28)
                    Widgets.DrawAltRect(rowRect);
                Widgets.DrawHighlightIfMouseover(rowRect);

                Widgets.Label(new Rect(5f, curY, 150f, 28f), pawn.LabelCap);
                Widgets.Label(new Rect(160f, curY, 80f, 28f),
                    pawn.health.summaryHealth.SummaryHealthPercent.ToStringPercent());

                if (Widgets.ButtonText(new Rect(viewRect.width - 80f, curY, 75f, 24f), "Select"))
                {
                    CameraJumper.TryJumpAndSelect(pawn);
                }

                curY += 28f;
            }

            scrollViewHeight = curY;
            Widgets.EndScrollView();
        }
    }
}
```

### MainButtonDef XML

Register your MainTabWindow with a `MainButtonDef`:

```xml
<MainButtonDef>
    <defName>MyPanel</defName>
    <label>My Panel</label>
    <tabWindowClass>MyMod.MainTabWindow_MyPanel</tabWindowClass>
    <order>800</order>
    <validWithoutMap>false</validWithoutMap>
    <iconPath>UI/MainButtons/MyPanel</iconPath>
    <description>Opens the custom panel.</description>
    <!-- Optional: require research -->
    <!-- <minimumScreenWidth>0</minimumScreenWidth> -->
</MainButtonDef>
```

**Field reference:**
- `order` -- Position in the bottom bar (lower = further left)
- `validWithoutMap` -- Show when no map is loaded (e.g., world view)
- `iconPath` -- Path to 32x32 icon in `Textures/` folder
- `tabWindowClass` -- Full class name of your MainTabWindow subclass
- `minimumScreenWidth` -- Minimum screen resolution to show button (0 = always)

### InspectPaneUtility

The `InspectPaneUtility` class provides helper methods for the inspect pane:

```csharp
// Get the label for an inspected thing
string label = InspectPaneUtility.AdjustedLabelFor(things, rect);

// Check if inspect pane is open
bool isOpen = MainButtonDefOf.Inspect.TabWindow != null;

// Toggle inspect pane
MainButtonDefOf.Inspect.TabWindow?.Close();
```

## See Also

- [Window System](window-system.md) -- Base Window class and lifecycle
- [Gizmo System](gizmo-system.md) -- Bottom-bar action buttons
- [Widgets and Drawing](widgets-drawing.md) -- Drawing UI inside tabs
- [Mod Settings UI](mod-settings-ui.md) -- Settings windows
