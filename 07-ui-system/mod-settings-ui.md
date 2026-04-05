# Mod Settings UI

RimWorld provides a built-in system for mods to expose user-configurable settings through the game's Options menu. The system consists of two classes: `Mod` (the UI entry point) and `ModSettings` (the serializable data store).

## Architecture

```
Mod (Verse)
  - DoSettingsWindowContents(Rect inRect)   // Draw the settings UI
  - SettingsCategory()                       // Return display name
  - GetSettings<T>()                         // Access ModSettings instance

ModSettings (Verse)
  - ExposeData()                             // Serialize/deserialize with Scribe
```

The game's options menu lists all mods that return a non-empty string from `SettingsCategory()`. When a player clicks on a mod, `DoSettingsWindowContents()` is called to render the settings panel.

## Basic Implementation

### ModSettings Class

Define your settings as public fields and serialize them in `ExposeData()`:

```csharp
using Verse;

namespace MyMod
{
    public class MyModSettings : ModSettings
    {
        // Settings fields with defaults
        public bool enableFeature = true;
        public bool showNotifications = true;
        public float intensity = 0.5f;
        public int maxCount = 10;
        public string customName = "Default";

        // Serialize/deserialize
        public override void ExposeData()
        {
            base.ExposeData();

            Scribe_Values.Look(ref enableFeature, "enableFeature", true);
            Scribe_Values.Look(ref showNotifications, "showNotifications", true);
            Scribe_Values.Look(ref intensity, "intensity", 0.5f);
            Scribe_Values.Look(ref maxCount, "maxCount", 10);
            Scribe_Values.Look(ref customName, "customName", "Default");
        }
    }
}
```

### Mod Class

Override `DoSettingsWindowContents()` to draw the UI and `SettingsCategory()` to provide the display name:

```csharp
using UnityEngine;
using Verse;

namespace MyMod
{
    public class MyMod : Mod
    {
        public MyModSettings settings;

        public MyMod(ModContentPack content) : base(content)
        {
            settings = GetSettings<MyModSettings>();
        }

        // Draw the settings UI
        public override void DoSettingsWindowContents(Rect inRect)
        {
            Listing_Standard listing = new Listing_Standard();
            listing.Begin(inRect);

            listing.CheckboxLabeled(
                "Enable Feature",
                ref settings.enableFeature,
                "Enables the main feature of this mod.");

            listing.CheckboxLabeled(
                "Show Notifications",
                ref settings.showNotifications,
                "Display notification messages.");

            listing.Gap();

            listing.Label($"Intensity: {settings.intensity:P0}");
            settings.intensity = listing.Slider(settings.intensity, 0f, 1f);

            listing.Gap();

            listing.Label($"Max Count: {settings.maxCount}");
            settings.maxCount = (int)listing.Slider(settings.maxCount, 1f, 50f);

            listing.End();
            base.DoSettingsWindowContents(inRect);
        }

        // Name shown in the mod settings list
        public override string SettingsCategory()
        {
            return "My Mod Name";
        }
    }
}
```

## Scribe Serialization

The Scribe system handles reading and writing settings to XML files, stored in the `Config/` folder of the user's RimWorld data directory.

### Scribe_Values

For primitive types and enums:

```csharp
public override void ExposeData()
{
    base.ExposeData();

    Scribe_Values.Look(ref myBool, "myBool", defaultValue: false);
    Scribe_Values.Look(ref myInt, "myInt", defaultValue: 0);
    Scribe_Values.Look(ref myFloat, "myFloat", defaultValue: 1.0f);
    Scribe_Values.Look(ref myString, "myString", defaultValue: "");
    Scribe_Values.Look(ref myEnum, "myEnum", defaultValue: MyEnum.Default);
    Scribe_Values.Look(ref myColor, "myColor", defaultValue: Color.white);
    Scribe_Values.Look(ref myVector2, "myVector2", defaultValue: Vector2.zero);
    Scribe_Values.Look(ref myRect, "myRect", defaultValue: new Rect());
}
```

### Scribe_Defs

For Def references:

```csharp
Scribe_Defs.Look(ref myThingDef, "myThingDef");
```

### Scribe_Collections

For lists, dictionaries, and sets:

```csharp
Scribe_Collections.Look(ref myStringList, "myStringList", LookMode.Value);
Scribe_Collections.Look(ref myDefList, "myDefList", LookMode.Def);
Scribe_Collections.Look(ref myDict, "myDict", LookMode.Value, LookMode.Value);
Scribe_Collections.Look(ref myDefDict, "myDefDict", LookMode.Def, LookMode.Value);
```

### Scribe_Deep

For nested IExposable objects:

```csharp
Scribe_Deep.Look(ref myNestedObject, "myNestedObject");
```

## Common Settings UI Patterns

### Settings with Scrollable Content

When you have more settings than fit in the panel:

```csharp
private Vector2 scrollPosition;
private float scrollViewHeight;

public override void DoSettingsWindowContents(Rect inRect)
{
    Listing_Standard listing = new Listing_Standard();

    Rect viewRect = new Rect(0f, 0f, inRect.width - 16f, scrollViewHeight);
    listing.BeginScrollView(inRect, ref scrollPosition, ref viewRect);

    // Many settings here...
    listing.CheckboxLabeled("Option 1", ref settings.opt1);
    listing.CheckboxLabeled("Option 2", ref settings.opt2);
    listing.CheckboxLabeled("Option 3", ref settings.opt3);
    // ... potentially dozens more ...

    listing.EndScrollView(ref viewRect);
    scrollViewHeight = viewRect.height;
}
```

### Settings with Validation

Validate and clamp values after the user changes them:

```csharp
listing.Label($"Spawn Rate: {settings.spawnRate}");
settings.spawnRate = (int)listing.Slider(settings.spawnRate, 1f, 100f);

// Text input with validation
string buffer = settings.maxCount.ToString();
listing.TextFieldNumeric(ref settings.maxCount, ref buffer, 1f, 999f);

// Clamp after assignment
settings.maxCount = Mathf.Clamp(settings.maxCount, 1, 999);
```

### Reset to Defaults Button

```csharp
public override void DoSettingsWindowContents(Rect inRect)
{
    // Reserve space for reset button at bottom
    Rect settingsRect = new Rect(inRect.x, inRect.y, inRect.width, inRect.height - 40f);
    Rect resetRect = new Rect(inRect.x, inRect.yMax - 35f, 150f, 30f);

    // Draw settings
    Listing_Standard listing = new Listing_Standard();
    listing.Begin(settingsRect);
    // ... settings ...
    listing.End();

    // Reset button
    if (Widgets.ButtonText(resetRect, "Reset to Defaults"))
    {
        settings.enableFeature = true;
        settings.showNotifications = true;
        settings.intensity = 0.5f;
        settings.maxCount = 10;
        settings.customName = "Default";
    }
}
```

Alternatively, create a reset method on your settings class:

```csharp
public class MyModSettings : ModSettings
{
    // ... fields ...

    public void ResetToDefaults()
    {
        enableFeature = true;
        showNotifications = true;
        intensity = 0.5f;
        maxCount = 10;
        customName = "Default";
    }
}
```

## Multi-Tab Settings

For mods with many settings, organize them into tabs. Since RimWorld's settings panel does not natively support tabs, you implement them manually.

### Tab-Based Settings Pattern

```csharp
public class MyMod : Mod
{
    public MyModSettings settings;
    private enum SettingsTab { General, Advanced, Display, Debug }
    private SettingsTab currentTab = SettingsTab.General;

    public MyMod(ModContentPack content) : base(content)
    {
        settings = GetSettings<MyModSettings>();
    }

    public override void DoSettingsWindowContents(Rect inRect)
    {
        // Draw tab buttons at the top
        float tabHeight = 35f;
        Rect tabBarRect = new Rect(0f, 0f, inRect.width, tabHeight);
        DrawTabBar(tabBarRect);

        // Content area below tabs
        Rect contentRect = new Rect(0f, tabHeight + 5f, inRect.width,
            inRect.height - tabHeight - 5f);

        switch (currentTab)
        {
            case SettingsTab.General:
                DrawGeneralSettings(contentRect);
                break;
            case SettingsTab.Advanced:
                DrawAdvancedSettings(contentRect);
                break;
            case SettingsTab.Display:
                DrawDisplaySettings(contentRect);
                break;
            case SettingsTab.Debug:
                DrawDebugSettings(contentRect);
                break;
        }
    }

    private void DrawTabBar(Rect rect)
    {
        List<TabRecord> tabs = new List<TabRecord>
        {
            new TabRecord("General",
                () => currentTab = SettingsTab.General,
                currentTab == SettingsTab.General),
            new TabRecord("Advanced",
                () => currentTab = SettingsTab.Advanced,
                currentTab == SettingsTab.Advanced),
            new TabRecord("Display",
                () => currentTab = SettingsTab.Display,
                currentTab == SettingsTab.Display),
            new TabRecord("Debug",
                () => currentTab = SettingsTab.Debug,
                currentTab == SettingsTab.Debug)
        };

        // Adjust content rect to account for tabs
        Rect tabContentRect = new Rect(rect.x, rect.y + rect.height,
            rect.width, 0f);
        TabDrawer.DrawTabs(tabContentRect, tabs);
    }

    private void DrawGeneralSettings(Rect rect)
    {
        Listing_Standard listing = new Listing_Standard();
        listing.Begin(rect);

        listing.CheckboxLabeled("Enable Feature", ref settings.enableFeature);
        listing.CheckboxLabeled("Show Notifications", ref settings.showNotifications);

        listing.End();
    }

    private void DrawAdvancedSettings(Rect rect)
    {
        Listing_Standard listing = new Listing_Standard();
        listing.Begin(rect);

        listing.Label($"Intensity: {settings.intensity:P0}");
        settings.intensity = listing.Slider(settings.intensity, 0f, 1f);

        listing.Label($"Max Count: {settings.maxCount}");
        settings.maxCount = (int)listing.Slider(settings.maxCount, 1f, 100f);

        listing.End();
    }

    private void DrawDisplaySettings(Rect rect) { /* ... */ }
    private void DrawDebugSettings(Rect rect) { /* ... */ }

    public override string SettingsCategory() => "My Mod";
}
```

### Button-Based Tabs (Alternative)

If `TabDrawer` is not desired, use `Widgets.ButtonText`:

```csharp
private void DrawTabBar(Rect rect)
{
    string[] tabNames = { "General", "Advanced", "Display", "Debug" };
    float tabWidth = rect.width / tabNames.Length;

    for (int i = 0; i < tabNames.Length; i++)
    {
        Rect tabRect = new Rect(rect.x + i * tabWidth, rect.y, tabWidth - 2f, rect.height);
        bool isActive = (int)currentTab == i;

        // Highlight active tab
        if (isActive)
        {
            Widgets.DrawBoxSolid(tabRect, new Color(0.2f, 0.2f, 0.2f, 0.8f));
        }

        if (Widgets.ButtonText(tabRect, tabNames[i], drawBackground: !isActive))
        {
            currentTab = (SettingsTab)i;
        }
    }
}
```

## Accessing Settings from Other Classes

### Static Settings Access

The simplest approach: make a static reference.

```csharp
public class MyMod : Mod
{
    public static MyModSettings Settings;

    public MyMod(ModContentPack content) : base(content)
    {
        Settings = GetSettings<MyModSettings>();
    }
}

// Usage anywhere:
if (MyMod.Settings.enableFeature)
{
    // ...
}
```

### Via LoadedModManager

If you do not want a static reference:

```csharp
MyModSettings settings = LoadedModManager.GetMod<MyMod>().GetSettings<MyModSettings>();
```

### Saving Settings Manually

Settings are saved automatically when the game saves. To force a save (e.g., after changing settings in a custom dialog):

```csharp
settings.Write();
```

## Settings with Complex Data

### List Settings

```csharp
public class MyModSettings : ModSettings
{
    public List<string> blockedNames = new List<string>();

    public override void ExposeData()
    {
        base.ExposeData();
        Scribe_Collections.Look(ref blockedNames, "blockedNames", LookMode.Value);

        // Ensure list is initialized after loading
        if (blockedNames == null)
            blockedNames = new List<string>();
    }
}
```

### Dictionary Settings

```csharp
public class MyModSettings : ModSettings
{
    public Dictionary<string, bool> featureFlags = new Dictionary<string, bool>();

    public override void ExposeData()
    {
        base.ExposeData();
        Scribe_Collections.Look(ref featureFlags, "featureFlags",
            LookMode.Value, LookMode.Value);

        if (featureFlags == null)
            featureFlags = new Dictionary<string, bool>();
    }
}
```

### Drawing a List Editor

```csharp
private Vector2 listScrollPos;
private string newEntry = "";

private void DrawListEditor(Rect rect)
{
    // Add entry row
    Rect addRow = new Rect(rect.x, rect.y, rect.width, 30f);
    Rect inputRect = new Rect(addRow.x, addRow.y, addRow.width - 85f, 28f);
    Rect addBtnRect = new Rect(addRow.xMax - 80f, addRow.y, 80f, 28f);

    newEntry = Widgets.TextField(inputRect, newEntry);
    if (Widgets.ButtonText(addBtnRect, "Add") && !string.IsNullOrWhiteSpace(newEntry))
    {
        settings.blockedNames.Add(newEntry.Trim());
        newEntry = "";
    }

    // Scrollable list
    Rect listRect = new Rect(rect.x, rect.y + 35f, rect.width, rect.height - 35f);
    float viewHeight = settings.blockedNames.Count * 28f;
    Rect viewRect = new Rect(0f, 0f, listRect.width - 16f, viewHeight);

    Widgets.BeginScrollView(listRect, ref listScrollPos, viewRect);

    string toRemove = null;
    float curY = 0f;
    foreach (string name in settings.blockedNames)
    {
        Rect rowRect = new Rect(0f, curY, viewRect.width, 26f);
        Widgets.DrawHighlightIfMouseover(rowRect);

        Widgets.Label(new Rect(5f, curY, viewRect.width - 80f, 26f), name);

        if (Widgets.ButtonText(new Rect(viewRect.width - 70f, curY, 65f, 24f), "Remove"))
        {
            toRemove = name;
        }

        curY += 28f;
    }

    Widgets.EndScrollView();

    if (toRemove != null)
    {
        settings.blockedNames.Remove(toRemove);
    }
}
```

## Enum Dropdown Pattern

```csharp
public enum DifficultyLevel { Easy, Normal, Hard, Extreme }

// In DoSettingsWindowContents:
listing.Label("Difficulty Level:");
if (listing.ButtonTextLabeled("Current:", settings.difficulty.ToString()))
{
    List<FloatMenuOption> options = new List<FloatMenuOption>();
    foreach (DifficultyLevel level in Enum.GetValues(typeof(DifficultyLevel)))
    {
        DifficultyLevel localLevel = level;  // Capture for closure
        options.Add(new FloatMenuOption(
            level.ToString(),
            () => { settings.difficulty = localLevel; }
        ));
    }
    Find.WindowStack.Add(new FloatMenu(options));
}
```

## Localization in Settings

Use translation keys for all user-visible strings:

```csharp
listing.CheckboxLabeled(
    "MyMod.Settings.EnableFeature".Translate(),
    ref settings.enableFeature,
    "MyMod.Settings.EnableFeature.Tooltip".Translate()
);

listing.Label("MyMod.Settings.Intensity".Translate(settings.intensity.ToStringPercent()));
```

Corresponding `Languages/English/Keyed/Settings.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LanguageData>
    <MyMod.Settings.EnableFeature>Enable Feature</MyMod.Settings.EnableFeature>
    <MyMod.Settings.EnableFeature.Tooltip>Turns the main feature on or off.</MyMod.Settings.EnableFeature.Tooltip>
    <MyMod.Settings.Intensity>Intensity: {0}</MyMod.Settings.Intensity>
</LanguageData>
```

## Settings File Location

Settings are saved as XML in the user's config folder:

- **Windows:** `%APPDATA%\..\LocalLow\Ludeon Studios\RimWorld by Ludeon Studios\Config\`
- **macOS:** `~/Library/Application Support/RimWorld/Config/`
- **Linux:** `~/.config/unity3d/Ludeon Studios/RimWorld by Ludeon Studios/Config/`

Each mod's settings file is named `Mod_<PackageId>_<SettingsClassName>.xml`.

## Real-World Example: RimTalk Settings Pattern

RimTalk uses a partial-class pattern with multiple files for its settings:

```
Settings_Basic.cs      -- General mod settings
Settings_Api.cs        -- API configuration
Settings_PromptPreset.cs -- Prompt preset editor
Settings_ContextFilter.cs -- Context filter toggles
Settings_EventFilter.cs -- Event filter toggles
Settings_AIInstruction.cs -- AI instruction editor
RimTalkSettings.cs     -- ModSettings subclass with ExposeData
```

This pattern keeps each settings tab in its own file while sharing state through partial classes. The `Mod` subclass calls different `Draw*Settings()` methods based on the active tab.

## See Also

- [Widgets and Drawing](widgets-drawing.md) -- UI widgets used in settings panels
- [Window System](window-system.md) -- Custom windows beyond settings
