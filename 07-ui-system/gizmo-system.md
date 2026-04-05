# Gizmo System

Gizmos are the clickable icons that appear at the bottom of the screen when a pawn, building, or other object is selected. They include the Draft button, abilities, building actions, and architect tool categories. The gizmo system is built on an inheritance hierarchy rooted in the abstract `Gizmo` class.

## Class Hierarchy

```
Gizmo (abstract, Verse)
 +-- Command (abstract, Verse)
 |    +-- Command_Action          -- Simple click action
 |    +-- Command_Toggle          -- On/off toggle with checkbox
 |    +-- Command_Target          -- Click-then-select-target
 |    +-- Command_VerbTarget      -- Verb-based targeting
 |    +-- Command_Ability         -- Pawn ability activation
 |    +-- Designator (abstract, RimWorld)
 |         +-- Designator_Place
 |         |    +-- Designator_Build
 |         +-- Designator_Cancel
 |         +-- Designator_Deconstruct
 |         +-- Designator_ZoneAdd
 |         +-- Designator_Hunt
 |         +-- ... (many more)
```

## Gizmo Base Class

The abstract `Gizmo` class defines the contract for all interactive bottom-bar icons.

### Fields and Properties

```csharp
public abstract class Gizmo
{
    public bool disabled;                     // Grayed out, not clickable
    public string disabledReason;             // Tooltip explaining why disabled
    public bool alsoClickIfOtherInGroupClicked = true;
    public float order;                       // Sort order (lower = further left)

    public const float Height = 75f;          // Standard gizmo height

    public virtual bool Visible => true;      // Override to conditionally hide
}
```

### Abstract and Virtual Methods

```csharp
// Required overrides:
public abstract GizmoResult GizmoOnGUI(Vector2 topLeft, float maxWidth, ...);
public abstract float GetWidth(float maxWidth);

// Optional overrides:
public virtual void GizmoUpdateOnMouseover() { }
public virtual void ProcessInput(Event ev) { }
public virtual bool GroupsWith(Gizmo other) => false;
public virtual void MergeWith(Gizmo other) { }
public virtual bool InheritInteractionsFrom(Gizmo other) => true;
public virtual bool InheritFloatMenuInteractionsFrom(Gizmo other) => true;

// Disable with reason
public void Disable(string reason = null)
{
    disabled = true;
    disabledReason = reason;
}
```

## Command Class

`Command` extends `Gizmo` with visual properties (icon, label, hotkey) and standard rendering logic. This is the base class you will most often work with.

### Fields

```csharp
public abstract class Command : Gizmo
{
    public string defaultLabel;        // Text shown on the gizmo
    public string defaultDesc;         // Tooltip description
    public Texture2D icon;             // Icon texture
    public float iconAngle;            // Rotation of the icon
    public Vector2 iconProportions;    // Aspect ratio for icon fitting
    public Rect iconTexCoords;         // UV coordinates for icon atlas
    public float iconDrawScale = 1f;   // Scale factor for icon
    public Vector2 iconOffset;         // Offset for icon position
    public Color defaultIconColor = Color.white;

    public KeyBindingDef hotKey;       // Keyboard shortcut
    public SoundDef activateSound;     // Sound played on activation
    public int groupKey;               // Group ID for merging similar gizmos
    public string tutorTag;            // Tutorial system tag
    public bool shrinkable;            // Can display in compact mode

    // Background textures (static, shared)
    public static readonly Texture2D BGTex;
    public static readonly Texture2D BGTexShrunk;
}
```

### Virtual Properties

```csharp
public virtual string Label => defaultLabel;
public virtual string LabelCap => Label?.CapitalizeFirst();
public virtual string Desc => defaultDesc;
public virtual Color IconDrawColor => defaultIconColor;
public virtual string HighlightTag => tutorTag;
```

### Grouping Logic

Commands with matching criteria are grouped when multiple things are selected:

```csharp
public override bool GroupsWith(Gizmo other)
{
    Command otherCommand = other as Command;
    if (otherCommand == null) return false;

    // Group if any of these match:
    // - same hotKey
    // - same label (when non-null)
    // - same icon (reference equality)
    // - same groupKey (when non-zero and equal)
    return (hotKey == otherCommand.hotKey && hotKey != null)
        || (Label == otherCommand.Label && Label != null)
        || (icon == otherCommand.icon && icon != null)
        || (groupKey != 0 && groupKey == otherCommand.groupKey);
}
```

## Command_Action

The simplest and most common gizmo type. Click it, and an action fires.

```csharp
public class Command_Action : Command
{
    public Action action;

    public override void ProcessInput(Event ev)
    {
        base.ProcessInput(ev);   // Plays activateSound
        action();
    }
}
```

### Usage Example

```csharp
public override IEnumerable<Gizmo> GetGizmos()
{
    foreach (Gizmo g in base.GetGizmos())
        yield return g;

    yield return new Command_Action
    {
        defaultLabel = "Activate",
        defaultDesc = "Activates the device.",
        icon = ContentFinder<Texture2D>.Get("UI/Commands/Activate"),
        action = () =>
        {
            // Your logic here
            Log.Message("Device activated!");
        },
        hotKey = KeyBindingDefOf.Misc1,
        activateSound = SoundDefOf.Click
    };
}
```

### Disabled Gizmo

```csharp
var gizmo = new Command_Action
{
    defaultLabel = "Repair",
    defaultDesc = "Repairs the structure.",
    icon = ContentFinder<Texture2D>.Get("UI/Commands/Repair"),
    action = () => { DoRepair(); }
};

if (!HasResources())
{
    gizmo.Disable("Not enough resources to repair.");
}

yield return gizmo;
```

## Command_Toggle

A gizmo that displays a checkbox and toggles a boolean state.

```csharp
public class Command_Toggle : Command
{
    public Func<bool> isActive;       // Returns current toggle state
    public Action toggleAction;        // Called when toggled
    public SoundDef turnOnSound;       // Sound when toggling on
    public SoundDef turnOffSound;      // Sound when toggling off

    // Renders checkbox over the gizmo icon
    public override GizmoResult GizmoOnGUI(Vector2 topLeft, float maxWidth, ...)
    {
        // ... draws the standard command, plus a checkbox texture ...
    }

    public override void ProcessInput(Event ev)
    {
        toggleAction();
    }

    // Groups only with toggles that share the same active state
    public override bool InheritInteractionsFrom(Gizmo other)
    {
        Command_Toggle otherToggle = other as Command_Toggle;
        if (otherToggle == null) return false;
        return isActive() == otherToggle.isActive();
    }
}
```

### Usage Example

```csharp
yield return new Command_Toggle
{
    defaultLabel = "Auto-Repair",
    defaultDesc = "Toggle automatic repair mode.",
    icon = ContentFinder<Texture2D>.Get("UI/Commands/AutoRepair"),
    isActive = () => autoRepairEnabled,
    toggleAction = () =>
    {
        autoRepairEnabled = !autoRepairEnabled;
    },
    hotKey = KeyBindingDefOf.Misc2,
    turnOnSound = SoundDefOf.Checkbox_TurnedOn,
    turnOffSound = SoundDefOf.Checkbox_TurnedOff
};
```

## Command_Target

A gizmo that enters a targeting mode. The player clicks the gizmo, then clicks a target on the map.

```csharp
public class Command_Target : Command
{
    public Action<Thing> action;
    public TargetingParameters targetingParams;

    public override void ProcessInput(Event ev)
    {
        base.ProcessInput(ev);
        SoundDefOf.Tick_Tiny.PlayOneShotOnCamera();
        Find.Targeter.BeginTargeting(targetingParams, delegate(LocalTargetInfo target)
        {
            action(target.Thing);
        });
    }

    public override bool InheritInteractionsFrom(Gizmo other) => false;
}
```

### Usage Example

```csharp
yield return new Command_Target
{
    defaultLabel = "Heal Target",
    defaultDesc = "Select a pawn to heal.",
    icon = ContentFinder<Texture2D>.Get("UI/Commands/Heal"),
    targetingParams = new TargetingParameters
    {
        canTargetPawns = true,
        canTargetBuildings = false,
        canTargetSelf = false,
        mapObjectTargetsMustBeAutoAttackable = false,
        validator = (TargetInfo t) => t.Thing is Pawn p && p.health.HasHediffsNeedingTend()
    },
    action = (Thing target) =>
    {
        Pawn targetPawn = (Pawn)target;
        HealPawn(targetPawn);
    }
};
```

## GetGizmos() Override Pattern

Gizmos are provided by overriding `GetGizmos()` on `Thing`, `ThingComp`, `WorldObject`, or `Hediff`.

### On a ThingWithComps / Building

```csharp
public class MyBuilding : Building
{
    private bool isActive = false;

    public override IEnumerable<Gizmo> GetGizmos()
    {
        // Always yield base gizmos first
        foreach (Gizmo g in base.GetGizmos())
            yield return g;

        // Action button
        yield return new Command_Action
        {
            defaultLabel = "Do Thing",
            defaultDesc = "Performs the thing.",
            icon = ContentFinder<Texture2D>.Get("UI/Commands/MyIcon"),
            action = () => { PerformAction(); },
            order = -100f  // Appear before default gizmos
        };

        // Toggle
        yield return new Command_Toggle
        {
            defaultLabel = "Active",
            defaultDesc = "Toggle active state.",
            icon = ContentFinder<Texture2D>.Get("UI/Commands/Power"),
            isActive = () => isActive,
            toggleAction = () => { isActive = !isActive; }
        };

        // Conditional gizmo
        if (DebugSettings.godMode)
        {
            yield return new Command_Action
            {
                defaultLabel = "DEV: Reset",
                action = () => { ResetState(); }
            };
        }
    }
}
```

### On a ThingComp

ThingComps use `CompGetGizmosExtra()` instead:

```csharp
public class CompMyFeature : ThingComp
{
    public override IEnumerable<Gizmo> CompGetGizmosExtra()
    {
        foreach (Gizmo g in base.CompGetGizmosExtra())
            yield return g;

        yield return new Command_Action
        {
            defaultLabel = "Comp Action",
            defaultDesc = "An action from a ThingComp.",
            icon = ContentFinder<Texture2D>.Get("UI/Commands/CompIcon"),
            action = () => { DoCompAction(); }
        };
    }
}
```

### On a Hediff

```csharp
public class Hediff_MyImplant : HediffWithComps
{
    public override IEnumerable<Gizmo> GetGizmos()
    {
        foreach (Gizmo g in base.GetGizmos())
            yield return g;

        yield return new Command_Action
        {
            defaultLabel = "Activate Implant",
            defaultDesc = "Uses the implanted device.",
            icon = ContentFinder<Texture2D>.Get("UI/Commands/Implant"),
            action = () => { ActivateImplant(); }
        };
    }
}
```

## Gizmo Ordering

The `order` field controls left-to-right positioning. Lower values appear further left.

```csharp
// Appear before standard gizmos
yield return new Command_Action { order = -200f, ... };

// Default position (order = 0)
yield return new Command_Action { ... };

// Appear after standard gizmos
yield return new Command_Action { order = 100f, ... };
```

## Gizmo Grouping and Merging

When multiple things are selected, gizmos with the same identity (determined by `GroupsWith()`) are merged:

```csharp
// Use groupKey for explicit grouping
yield return new Command_Action
{
    groupKey = 987654,  // Unique group identifier
    defaultLabel = "Mass Action",
    action = () => { DoForSelected(); }
};
```

When grouped, clicking one gizmo fires the action on all grouped instances (unless `alsoClickIfOtherInGroupClicked` is false).

## GizmoGridDrawer

The `GizmoGridDrawer` class handles rendering all gizmos in the bottom bar. You rarely interact with it directly, but it is useful to understand:

- `GizmoGridDrawer.DrawGizmoGrid()` is called by `MainTabWindow_Inspect` to render gizmos
- It collects gizmos from selected objects, applies grouping, sorts by `order`, and draws them in a horizontal grid
- Standard gizmo size is 75x75 pixels
- Gizmos can shrink when `shrinkable = true` and space is limited

## Designator

`Designator` extends `Command` and represents architect-mode tools (Build, Mine, Cut Plants, etc.). Designators have map-targeting behavior.

### Key Methods

```csharp
public abstract class Designator : Command
{
    // Can this cell be designated?
    public abstract AcceptanceReport CanDesignateCell(IntVec3 loc);

    // Can this specific thing be designated?
    public virtual AcceptanceReport CanDesignateThing(Thing t);

    // Perform designation on a cell
    public virtual void DesignateSingleCell(IntVec3 c);

    // Perform designation on a thing
    public virtual void DesignateThing(Thing t);

    // Multi-cell designation (drag area)
    public virtual void DesignateMultiCell(IEnumerable<IntVec3> cells);

    // Render visual highlight over valid cells
    public virtual void RenderHighlight(List<IntVec3> dragCells);

    // Called after designation completes
    public virtual void FinalizeDesignationSucceeded();
    public virtual void FinalizeDesignationFailed();
}
```

### Custom Designator Example

```csharp
public class Designator_CleanArea : Designator
{
    public Designator_CleanArea()
    {
        defaultLabel = "Clean Area";
        defaultDesc = "Designate an area to be cleaned.";
        icon = ContentFinder<Texture2D>.Get("UI/Designators/Clean");
        useMouseIcon = true;
    }

    public override AcceptanceReport CanDesignateCell(IntVec3 loc)
    {
        if (!loc.InBounds(Map)) return false;
        if (loc.GetFilthList(Map).Count == 0)
            return new AcceptanceReport("No filth to clean.");
        return AcceptanceReport.WasAccepted;
    }

    public override void DesignateSingleCell(IntVec3 c)
    {
        foreach (Filth filth in c.GetFilthList(Map).ToList())
        {
            filth.Destroy();
        }
    }
}
```

## Gizmo Icons

### Loading Textures

```csharp
// Load from Textures/ folder in your mod
Texture2D myIcon = ContentFinder<Texture2D>.Get("UI/Commands/MyIcon");

// With fallback
Texture2D myIcon = ContentFinder<Texture2D>.Get("UI/Commands/MyIcon", reportFailure: false)
    ?? BaseContent.BadTex;
```

**Texture path conventions:**
- Icons go in `Textures/UI/Commands/` in your mod folder
- Standard gizmo icon size is 64x64 pixels (rendered at 75x75 with padding)
- PNG format with transparency
- Path is relative to `Textures/` without file extension

### Icon Customization

```csharp
yield return new Command_Action
{
    icon = myTexture,
    iconAngle = 45f,           // Rotate icon 45 degrees
    iconDrawScale = 0.8f,      // Scale down to 80%
    iconOffset = new Vector2(2f, -2f),  // Nudge icon position
    defaultIconColor = Color.cyan       // Tint the icon
};
```

## Adding Gizmos via Harmony

If you cannot subclass the target class, use a Harmony postfix:

```csharp
[HarmonyPatch(typeof(Pawn), nameof(Pawn.GetGizmos))]
public static class Pawn_GetGizmos_Patch
{
    public static void Postfix(Pawn __instance, ref IEnumerable<Gizmo> __result)
    {
        // Wrap the result to append additional gizmos
        __result = AddGizmos(__instance, __result);
    }

    private static IEnumerable<Gizmo> AddGizmos(Pawn pawn, IEnumerable<Gizmo> original)
    {
        foreach (Gizmo g in original)
            yield return g;

        if (pawn.IsColonistPlayerControlled)
        {
            yield return new Command_Action
            {
                defaultLabel = "Custom Action",
                icon = ContentFinder<Texture2D>.Get("UI/Commands/Custom"),
                action = () => { /* ... */ }
            };
        }
    }
}
```

## See Also

- [Window System](window-system.md) -- Windows and dialogs
- [Inspector Tabs](inspector-tabs.md) -- Tabs in the inspect pane
- [Widgets and Drawing](widgets-drawing.md) -- Drawing UI controls
