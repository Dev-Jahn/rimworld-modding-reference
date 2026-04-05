# Widgets and Drawing

RimWorld uses Unity's Immediate Mode GUI (IMGUI). All drawing is done imperatively every frame inside `DoWindowContents()`, `FillTab()`, or similar methods. There is no retained-mode scene graph -- you draw every element every frame, and the system handles events (clicks, hovers) during the same draw pass.

## Core Concepts

### The IMGUI Event Model

Each frame, Unity calls your GUI code multiple times with different `Event.current.type` values:

- `EventType.Layout` -- Compute layout
- `EventType.Repaint` -- Draw elements
- `EventType.MouseDown` / `MouseUp` -- Handle clicks
- `EventType.KeyDown` / `KeyUp` -- Handle keyboard

Widgets like `ButtonText` return `true` on the frame the click event fires. You do not register callbacks -- you check return values inline.

### Rect-Based Layout

All widgets take a `Rect` parameter defining their position and size. You build layouts by calculating Rects manually or using `Listing_Standard` for automatic vertical flow.

```csharp
// Manual rect positioning
Rect labelRect = new Rect(x: 0f, y: 0f, width: 200f, height: 25f);
Rect buttonRect = new Rect(x: 0f, y: 30f, width: 120f, height: 35f);
```

## Widgets Class (Verse.Widgets)

The `Widgets` class is the primary toolkit for drawing UI controls. All methods are static.

### Labels and Text

```csharp
// Simple text label
Widgets.Label(Rect rect, string label);
Widgets.Label(Rect rect, GUIContent content);

// Scrollable label (for long text that may overflow)
Widgets.LabelScrollable(Rect rect, string label, ref Vector2 scrollbarPosition,
    bool dontConsumeScrollEventsIfNoScrollbar = false,
    bool takeScrollbarSpaceEvenIfNoScrollbar = false);

// Label that caches and updates rect height based on content
Widgets.LabelCacheHeight(ref Rect rect, string label,
    bool renderLabel = true, bool forceInvalidation = false);

// List separator with centered label
Widgets.ListSeparator(ref float curY, float width, string label);

// "None" label centered in area
Widgets.NoneLabel(float y, float width, string customLabel = null);
Widgets.NoneLabelCenteredVertically(Rect rect, string customLabel = null);
```

### Buttons

```csharp
// Standard text button -- returns true when clicked
bool clicked = Widgets.ButtonText(Rect rect, string label,
    bool drawBackground = true,
    bool doMouseoverSound = true,
    bool active = true);

// Text button with custom color
bool clicked = Widgets.ButtonText(Rect rect, string label,
    bool drawBackground, bool doMouseoverSound,
    Color textColor, bool active);

// Image button (icon)
bool clicked = Widgets.ButtonImage(Rect butRect, Texture2D tex);
bool clicked = Widgets.ButtonImage(Rect butRect, Texture2D tex,
    Color baseColor, Color mouseoverColor);

// Fitted image button (scales icon to fit rect while preserving aspect ratio)
bool clicked = Widgets.ButtonImageFitted(Rect butRect, Texture2D tex);

// Image button with background
bool clicked = Widgets.ButtonImageWithBG(Rect butRect, Texture2D image,
    Vector2? imageSize = null);

// Invisible button (hotspot with no visual)
bool clicked = Widgets.ButtonInvisible(Rect butRect, bool doMouseoverSound = true);

// Subtle button with optional fill bar
bool clicked = Widgets.ButtonTextSubtle(Rect rect, string label,
    float barPercent = 0f, float textLeftMargin = -1f,
    SoundDef mouseoverSound = null, Vector2 functionalSizeOffset = default);

// Custom-styled button
bool clicked = Widgets.CustomButtonText(ref Rect rect, string label,
    Color bgColor, Color textColor, Color borderColor,
    bool cacheHeight = false, int borderSize = 1,
    bool doMouseoverSound = true, bool active = true);

// Close button (standard X)
Widgets.CloseButtonFor(Rect rectToClose);

// Draggable variants (detect drag vs click)
bool clicked = Widgets.ButtonTextDraggable(Rect rect, string label, ...);
bool clicked = Widgets.ButtonImageDraggable(Rect butRect, Texture2D tex, ...);
bool clicked = Widgets.ButtonInvisibleDraggable(Rect butRect, bool doMouseoverSound = true);
```

### Checkboxes and Radio Buttons

```csharp
// Standalone checkbox
Widgets.Checkbox(Vector2 topLeft, ref bool checkOn, float size = 24f,
    bool disabled = false, bool paintable = false,
    Texture2D texChecked = null, Texture2D texUnchecked = null);

// Checkbox with label
Widgets.CheckboxLabeled(Rect rect, string label, ref bool checkOn,
    bool disabled = false, Texture2D texChecked = null,
    Texture2D texUnchecked = null, bool placeCheckboxNearText = false);

// Selectable checkbox (highlight row + checkbox)
bool selected = Widgets.CheckboxLabeledSelectable(Rect rect, string label,
    ref bool selected, ref bool checkOn);

// Multi-state checkbox (on/off/partial)
MultiCheckboxState newState = Widgets.CheckboxMulti(Rect rect,
    MultiCheckboxState state, bool paintable = false);

// Radio button
bool clicked = Widgets.RadioButton(Vector2 topLeft, bool chosen);
bool clicked = Widgets.RadioButton(float x, float y, bool chosen);
bool clicked = Widgets.RadioButtonLabeled(Rect rect, string labelText, bool chosen);
```

### Text Input

```csharp
// Single-line text field
string result = Widgets.TextField(Rect rect, string text);
string result = Widgets.TextField(Rect rect, string text,
    int maxLength, Regex inputValidator);

// Multi-line text area
string result = Widgets.TextArea(Rect rect, string text, bool readOnly = false);

// Scrollable text area
string result = Widgets.TextAreaScrollable(Rect rect, string text,
    ref Vector2 scrollbarPosition, bool readOnly = false);

// Labeled text entry
string result = Widgets.TextEntryLabeled(Rect rect, string label, string text);

// Numeric text field (with type validation)
Widgets.TextFieldNumeric<T>(Rect rect, ref T val, ref string buffer,
    float min = 0f, float max = float.MaxValue);

// Numeric with label
Widgets.TextFieldNumericLabeled<T>(Rect rect, string label,
    ref T val, ref string buffer, float min = 0f, float max = float.MaxValue);

// Percentage text field
Widgets.TextFieldPercent(Rect rect, ref float val, ref string buffer,
    float min = 0f, float max = 1f);
```

### Sliders and Ranges

```csharp
// Horizontal slider
float value = Widgets.HorizontalSlider(Rect rect, float value,
    float leftValue, float rightValue,
    bool middleAlignment = false,
    string label = null,
    string leftAlignedLabel = null,
    string rightAlignedLabel = null,
    float roundTo = -1f);

// Frequency slider
float freq = Widgets.FrequencyHorizontalSlider(Rect rect, float freq,
    float minFreq, float maxFreq, bool roundToInt = false);

// Float range (min-max double slider)
Widgets.FloatRange(Rect rect, int id, ref FloatRange range,
    float min = 0f, float max = 1f, string labelKey = null,
    ToStringStyle valueStyle = ToStringStyle.FloatTwo);

// Int range
Widgets.IntRange(Rect rect, int id, ref IntRange range,
    int min = 0, int max = 100, string labelKey = null, int minWidth = 0);

// Quality range
Widgets.QualityRange(Rect rect, int id, ref QualityRange range);

// Float range with type-in boxes
Widgets.FloatRangeWithTypeIn(Rect rect, int id, ref FloatRange fRange,
    float sliderMin, float sliderMax,
    ToStringStyle valueStyle = ToStringStyle.FloatTwo,
    string labelKey = null);

// Integer entry with +/- buttons
Widgets.IntEntry(Rect rect, ref int value, ref string editBuffer, int multiplier = 1);
```

### Progress Bars

```csharp
// Fillable bar
Widgets.FillableBar(Rect rect, float fillPercent);
Widgets.FillableBar(Rect rect, float fillPercent, Texture2D fillTex);
Widgets.FillableBar(Rect rect, float fillPercent,
    Texture2D fillTex, Texture2D bgTex, bool doBorder);

// Fillable bar with label
Widgets.FillableBarLabeled(Rect rect, float fillPercent,
    int labelWidth, string label);

// Change arrows overlay on a bar
Widgets.FillableBarChangeArrows(Rect barRect, float changeRate);
```

### Dropdowns

```csharp
// Generic dropdown button
Widgets.Dropdown<Target, Payload>(
    Rect rect,
    Target target,
    Func<Target, Payload> getPayload,
    Func<Target, IEnumerable<Widgets.DropdownMenuElement<Payload>>> menuGenerator,
    string buttonLabel = null,
    Texture2D buttonIcon = null,
    string dragLabel = null,
    Texture2D dragIcon = null,
    Action dropdownOpened = null,
    bool paintable = false
);
```

### ScrollView

```csharp
// Begin a scrollable region
Widgets.BeginScrollView(Rect outRect, ref Vector2 scrollPosition, Rect viewRect,
    bool showScrollbars = true);

// End the scrollable region
Widgets.EndScrollView();

// Horizontal scrolling
Widgets.ScrollHorizontal(Rect outRect, ref Vector2 scrollPosition, Rect viewRect,
    float ScrollWheelSpeed = 20f);
```

**Standard scroll view pattern:**

```csharp
private Vector2 scrollPosition;
private float scrollViewHeight = 0f;

public override void DoWindowContents(Rect inRect)
{
    Rect outRect = new Rect(0f, 0f, inRect.width, inRect.height);
    // viewRect width accounts for scrollbar (16px)
    Rect viewRect = new Rect(0f, 0f, outRect.width - 16f, scrollViewHeight);

    Widgets.BeginScrollView(outRect, ref scrollPosition, viewRect);

    float curY = 0f;

    // Draw your content, tracking curY
    Widgets.Label(new Rect(0f, curY, viewRect.width, 25f), "Item 1");
    curY += 28f;
    Widgets.Label(new Rect(0f, curY, viewRect.width, 25f), "Item 2");
    curY += 28f;
    // ...more items...

    // Update scroll height for next frame
    scrollViewHeight = curY;

    Widgets.EndScrollView();
}
```

### Drawing Primitives

```csharp
// Lines
Widgets.DrawLine(Vector2 start, Vector2 end, Color color, float width);
Widgets.DrawLineHorizontal(float x, float y, float length);
Widgets.DrawLineVertical(float x, float y, float length);

// Boxes and rectangles
Widgets.DrawBox(Rect rect, int thickness = 1);
Widgets.DrawBoxSolid(Rect rect, Color color);
Widgets.DrawRectFast(Rect position, Color color, GUIContent content = null);

// Backgrounds
Widgets.DrawWindowBackground(Rect rect);
Widgets.DrawMenuSection(Rect rect);
Widgets.DrawOptionBackground(Rect rect, bool selected);
Widgets.DrawShadowAround(Rect rect);

// Highlights
Widgets.DrawHighlight(Rect rect);
Widgets.DrawHighlightSelected(Rect rect);
Widgets.DrawHighlightIfMouseover(Rect rect);
Widgets.DrawLightHighlight(Rect rect);
Widgets.DrawTitleBG(Rect rect);
Widgets.DrawAltRect(Rect rect);

// Textures
Widgets.DrawTextureFitted(Rect outerRect, Texture tex, float scale);
Widgets.DrawTextureFitted(Rect outerRect, Texture tex, float scale,
    Vector2 texProportions, Rect texCoords, float angle = 0f, Material mat = null);
Widgets.DrawTextureRotated(Vector2 center, Texture tex, float angle, float scale = 1f);
Widgets.DrawTextureRotated(Rect rect, Texture tex, float angle);
Widgets.DrawTexturePart(Rect drawRect, Rect uvRect, Texture2D tex);
Widgets.DrawAtlas(Rect rect, Texture2D atlas, bool drawTop = true);
```

### Info Card and Icon Buttons

```csharp
// Info card "i" button
Widgets.InfoCardButton(float x, float y, Thing thing);
Widgets.InfoCardButton(float x, float y, Def def);
Widgets.InfoCardButton(float x, float y, ThingDef thingDef, ThingDef stuffDef);
Widgets.InfoCardButtonCentered(Rect rect, Thing thing);

// Thing icon
Widgets.ThingIcon(Rect rect, Thing thing, float alpha = 1f);
Widgets.ThingIcon(Rect rect, ThingDef thingDef);
```

## Text Class (Verse.Text)

The `Text` class manages global font and alignment state for all text rendering.

### Properties

```csharp
// Current font size (affects all subsequent text rendering)
Text.Font = GameFont.Small;   // Tiny, Small, Medium

// Text alignment
Text.Anchor = TextAnchor.UpperLeft;   // any Unity TextAnchor value

// Word wrapping
Text.WordWrap = true;   // enable/disable word wrap
```

### GameFont Enum

| Value | Description | Use Case |
|---|---|---|
| `GameFont.Tiny` | Smallest font | Fine print, dense data tables |
| `GameFont.Small` | Default font | Body text, labels, most UI |
| `GameFont.Medium` | Larger font | Headers, titles, section labels |

### Text Measurement

```csharp
// Calculate the size a string would occupy with current font settings
Vector2 size = Text.CalcSize("Hello World");

// Calculate the height needed for text at a given width
float height = Text.CalcHeight("Long text that might wrap...", maxWidth: 300f);
```

### Important: Restore State

The `Text` class uses global state. Always restore font, anchor, and word-wrap settings after changing them to avoid affecting other UI code:

```csharp
public override void DoWindowContents(Rect inRect)
{
    // Save state
    GameFont prevFont = Text.Font;
    TextAnchor prevAnchor = Text.Anchor;

    Text.Font = GameFont.Medium;
    Text.Anchor = TextAnchor.MiddleCenter;
    Widgets.Label(headerRect, "Title");

    // Restore state
    Text.Font = prevFont;
    Text.Anchor = prevAnchor;
}
```

Alternatively, RimWorld automatically resets `Text.Font`, `Text.Anchor`, and `Text.WordWrap` to defaults (`Small`, `UpperLeft`, `true`) at the start of each `OnGUI` frame via `Text.StartOfOnGUI()`. However, relying on this is fragile -- explicit restore is best practice.

### GUIStyle Access

```csharp
GUIStyle fontStyle = Text.CurFontStyle;          // Current font's GUIStyle
GUIStyle textFieldStyle = Text.CurTextFieldStyle;  // For text fields
GUIStyle textAreaStyle = Text.CurTextAreaStyle;    // For text areas
GUIStyle readOnlyStyle = Text.CurTextAreaReadOnlyStyle;

float lineHeight = Text.LineHeight;               // Current font line height
float lineSpacing = Text.SpaceBetweenLines;       // Space between lines
```

## Listing_Standard

`Listing_Standard` provides a vertical-flow layout system. It automatically positions elements one after another, handling spacing and alignment. This is the preferred way to build settings forms and simple vertical layouts.

### Basic Usage

```csharp
public override void DoWindowContents(Rect inRect)
{
    Listing_Standard listing = new Listing_Standard();
    listing.Begin(inRect);

    listing.Label("Section Header");
    listing.Gap(6f);
    listing.CheckboxLabeled("Enable Feature", ref myBool, "Tooltip text");
    listing.Label($"Current Value: {myFloat:F1}");
    myFloat = listing.Slider(myFloat, 0f, 100f);
    listing.GapLine();  // horizontal separator line
    if (listing.ButtonText("Click Me"))
    {
        DoSomething();
    }

    listing.End();
}
```

### Key Methods

```csharp
// Lifecycle
listing.Begin(Rect rect);
listing.End();

// Labels
listing.Label(string label, float maxHeight = -1f, string tooltip = null);
listing.LabelDouble(string leftLabel, string rightLabel);
listing.None();   // Displays centered "(none)" text

// Input
listing.TextEntry(string text, int lineCount = 1);
listing.TextEntryLabeled(string label, string text, int lineCount = 1);
listing.TextFieldNumeric<T>(ref T val, ref string buffer, float min, float max);
listing.TextFieldNumericLabeled<T>(string label, ref T val, ref string buffer,
    float min, float max);

// Checkboxes and radio buttons
listing.CheckboxLabeled(string label, ref bool checkOn,
    string tooltip = null, float height = 0f, float labelPct = 1f);
listing.CheckboxLabeledSelectable(string label, ref bool selected, ref bool checkOn);
listing.RadioButton(string label, bool active, float tabIn = 0f,
    string tooltip = null, float? tooltipDelay = null);

// Buttons
bool clicked = listing.ButtonText(string label, string highlightTag = null);
bool clicked = listing.ButtonTextLabeled(string label, string buttonLabel);
bool clicked = listing.ButtonImage(Texture2D tex, float width, float height);

// Slider
float value = listing.Slider(float val, float min, float max);

// Integer controls
listing.IntAdjuster(ref int val, int countChange, int min = 0);
listing.IntSetter(ref int val, int target, string label, float width = -1f);
listing.IntEntry(ref int val, ref string editBuffer, int multiplier = 1);
listing.IntRange(ref IntRange range, int min, int max);

// Spacing and separators
listing.Gap(float gapHeight = 12f);
listing.GapLine(float gapHeight = 12f);

// Sections (grouped inset areas)
Listing_Standard section = listing.BeginSection(float height);
// ... draw in section ...
listing.EndSection(section);

// ScrollView integration
listing.BeginScrollView(Rect outRect, ref Vector2 scrollPosition, ref Rect viewRect);
listing.EndScrollView(ref Rect viewRect);

// Selectable definition entries
listing.SelectableDef(string label, bool selected, Action deleteAction);

// Debug-only controls
listing.LabelCheckboxDebug(string label, ref bool checkOn);
listing.ButtonDebug(string label);

// Columns
listing.NewColumn();
listing.ColumnWidth;  // set column width for multi-column layouts

// Utility
Rect rect = listing.GetRect(float height);  // Reserve and return a rect of given height
float CurHeight { get; }                     // Current accumulated height
```

### Multi-Column Layout

```csharp
public override void DoWindowContents(Rect inRect)
{
    Listing_Standard listing = new Listing_Standard();
    listing.ColumnWidth = (inRect.width - 34f) / 3f;  // 3 columns with spacing
    listing.Begin(inRect);

    // First column
    listing.Label("Column 1 Header");
    listing.CheckboxLabeled("Option A", ref optA);
    listing.CheckboxLabeled("Option B", ref optB);

    // Second column
    listing.NewColumn();
    listing.Label("Column 2 Header");
    listing.CheckboxLabeled("Option C", ref optC);

    // Third column
    listing.NewColumn();
    listing.Label("Column 3 Header");

    listing.End();
}
```

### Sections (Grouped Content)

```csharp
Listing_Standard section = listing.BeginSection(height: 120f);
section.Label("Group Title");
section.CheckboxLabeled("Sub-option 1", ref subOpt1);
section.CheckboxLabeled("Sub-option 2", ref subOpt2);
listing.EndSection(section);
```

### ScrollView with Listing_Standard

```csharp
private Vector2 scrollPosition;
private Rect viewRect;

public override void DoWindowContents(Rect inRect)
{
    Listing_Standard listing = new Listing_Standard();
    listing.BeginScrollView(inRect, ref scrollPosition, ref viewRect);

    // Add many items -- they will scroll
    for (int i = 0; i < 100; i++)
    {
        listing.Label($"Item {i}");
    }

    listing.EndScrollView(ref viewRect);
}
```

## TooltipHandler

Add tooltips to any Rect region:

```csharp
// Simple string tooltip
TooltipHandler.TipRegion(rect, "This is a tooltip");

// TipSignal with priority
TooltipHandler.TipRegion(rect, new TipSignal("Important info", priority: 100));

// Tooltip with unique ID (prevents duplicate overlapping tooltips)
TooltipHandler.TipRegion(rect, new TipSignal(() => GetDynamicTooltip(), uniqueId));

// Clear tooltips for a region
TooltipHandler.ClearTooltipsFrom(rect);
```

**Best practice:** Call `TooltipHandler.TipRegion` after drawing the widget so the tooltip area matches the drawn element.

## Color Management

Colors are managed through Unity's `GUI.color` global state:

```csharp
// Save current color
Color prevColor = GUI.color;

// Set new color (affects all subsequent draws)
GUI.color = Color.red;
Widgets.Label(rect, "Red text!");

// Semi-transparent
GUI.color = new Color(1f, 1f, 1f, 0.5f);
Widgets.DrawTextureFitted(rect, myTexture, 1f);

// Restore
GUI.color = prevColor;
```

### Common Color Patterns

```csharp
// Disabled appearance
GUI.color = new Color(1f, 1f, 1f, 0.4f);
Widgets.Label(rect, "Disabled option");
GUI.color = Color.white;

// Alternating row colors
for (int i = 0; i < items.Count; i++)
{
    Rect rowRect = new Rect(0f, i * 28f, width, 28f);
    if (i % 2 == 1)
    {
        Widgets.DrawAltRect(rowRect);
    }
    Widgets.Label(rowRect, items[i].Label);
    Widgets.DrawHighlightIfMouseover(rowRect);
}
```

## GUI Groups

Unity's `GUI.BeginGroup()` / `GUI.EndGroup()` creates a local coordinate space:

```csharp
GUI.BeginGroup(outerRect);
// All coordinates are now relative to outerRect's top-left
Widgets.Label(new Rect(0f, 0f, 100f, 25f), "This is at outerRect's origin");
GUI.EndGroup();
```

**Warning:** Always match `BeginGroup` with `EndGroup`. Unmatched calls will corrupt the entire GUI rendering for the frame.

## Table / Grid Layout Pattern

RimWorld does not have a built-in table widget. Tables are built manually with Rects:

```csharp
private void DrawTable(Rect inRect, List<MyData> items)
{
    // Column definitions
    float[] colWidths = { 150f, 80f, 80f, 100f };
    string[] headers = { "Name", "Value", "Type", "Status" };

    float curX = 0f;
    float curY = 0f;

    // Draw headers
    Text.Font = GameFont.Small;
    Text.Anchor = TextAnchor.LowerLeft;
    for (int c = 0; c < headers.Length; c++)
    {
        Rect headerRect = new Rect(curX, curY, colWidths[c], 30f);
        Widgets.Label(headerRect, headers[c]);
        curX += colWidths[c];
    }
    curY += 32f;
    GUI.color = new Color(0.3f, 0.3f, 0.3f);
    Widgets.DrawLineHorizontal(0f, curY, inRect.width);
    GUI.color = Color.white;
    curY += 2f;

    // Draw rows
    Text.Anchor = TextAnchor.UpperLeft;
    for (int r = 0; r < items.Count; r++)
    {
        curX = 0f;
        Rect rowRect = new Rect(0f, curY, inRect.width, 28f);

        // Alternating background
        if (r % 2 == 1) Widgets.DrawAltRect(rowRect);
        Widgets.DrawHighlightIfMouseover(rowRect);

        Widgets.Label(new Rect(curX, curY, colWidths[0], 28f), items[r].Name);
        curX += colWidths[0];
        Widgets.Label(new Rect(curX, curY, colWidths[1], 28f), items[r].Value.ToString());
        curX += colWidths[1];
        Widgets.Label(new Rect(curX, curY, colWidths[2], 28f), items[r].Type);
        curX += colWidths[2];
        Widgets.Label(new Rect(curX, curY, colWidths[3], 28f), items[r].Status);

        curY += 28f;
    }
}
```

## Rect Manipulation Patterns

### Common Rect Operations

```csharp
// Split a rect into left/right parts
Rect leftHalf = inRect.LeftHalf();
Rect rightHalf = inRect.RightHalf();

// Split into left part of specific width
Rect leftPart = inRect.LeftPart(0.3f);   // 30% of width
Rect rightPart = inRect.RightPart(0.7f);  // 70% of width

// Contract (inset) a rect
Rect inset = inRect.ContractedBy(10f);     // 10px margin on all sides
Rect inset = inRect.ContractedBy(10f, 5f); // 10px horizontal, 5px vertical

// Expand a rect
Rect expanded = inRect.ExpandedBy(5f);

// Offset / move
Rect moved = new Rect(inRect.x + 20f, inRect.y + 10f, inRect.width, inRect.height);

// Rounded to integer pixels (avoids blurry rendering)
Rect rounded = inRect.Rounded();

// Get parts of a rect
float top = inRect.yMin;
float bottom = inRect.yMax;
float left = inRect.xMin;
float right = inRect.xMax;
Vector2 center = inRect.center;
```

### Building Layouts from Rects

```csharp
// Vertical stack pattern
float curY = inRect.y;
float width = inRect.width;

Rect headerRect = new Rect(inRect.x, curY, width, 40f);
curY += 45f;

Rect contentRect = new Rect(inRect.x, curY, width, inRect.height - curY - 40f);
curY = inRect.yMax - 35f;

Rect footerRect = new Rect(inRect.x, curY, width, 35f);
```

## Mouse Interaction Helpers

```csharp
// Check if mouse is over a rect
if (Mouse.IsOver(rect))
{
    // Highlight or show extra info
}

// Get mouse position in UI coordinates
Vector2 mousePos = Event.current.mousePosition;

// Get mouse position in map coordinates
Vector2 mouseMapPos = UI.MousePositionOnUIInverted;
```

## See Also

- [Window System](window-system.md) -- Window lifecycle and management
- [Gizmo System](gizmo-system.md) -- In-game button overlays
- [Mod Settings UI](mod-settings-ui.md) -- Settings forms with Listing_Standard
