# C# Modding Patterns

Core C# patterns and abstractions used throughout RimWorld modding.

## StaticConstructorOnStartup

Classes decorated with `[StaticConstructorOnStartup]` have their static constructors called during step 36 of the loading sequence -- just before the main menu appears, after all Defs are loaded and references are resolved. This is the standard entry point for mods that need to run initialization code.

```csharp
using System;
using Verse;

[StaticConstructorOnStartup]
public static class MyModInit
{
    static MyModInit()
    {
        // All Defs are loaded and available
        // DefOf fields are populated
        // Safe to load textures, materials, graphics (main thread)
        Log.Message("[MyMod] Static constructor running");

        // Apply Harmony patches
        var harmony = new HarmonyLib.Harmony("authorname.mymod");
        harmony.PatchAll();

        // Modify Defs at startup
        foreach (var def in DefDatabase<ThingDef>.AllDefs)
        {
            if (def.HasModExtension<MyModExtension>())
            {
                // Modify def properties
            }
        }
    }
}
```

### Key Properties

- Runs on the **main thread** (required for loading textures, materials, shaders, graphics, GameObjects, MaterialPropertyBlocks).
- Runs **after** all Defs are loaded and DefOf fields are filled.
- Runs **after** cross-references are resolved.
- Runs **before** the main menu is shown.
- The class does not need to be static, but the static constructor is what gets called.

---

## DefOf Classes

`[DefOf]` classes provide compile-time references to XML-defined Defs. Harmony auto-populates their fields from the DefDatabase.

```csharp
using RimWorld;
using Verse;

[DefOf]
public static class MyDefOf
{
    // Field names MUST match the defName in XML exactly
    public static ThingDef MyMod_CustomItem;
    public static RecipeDef MyMod_CustomRecipe;
    public static ThoughtDef MyMod_HappyThought;
    public static HediffDef MyMod_CustomHediff;
    public static ResearchProjectDef MyMod_CustomResearch;
    public static SoundDef MyMod_CustomSound;
    public static JobDef MyMod_CustomJob;

    // Static constructor ensures DefOf is initialized
    static MyDefOf()
    {
        DefOfHelper.EnsureInitializedInCtor(typeof(MyDefOf));
    }
}

// Usage anywhere in code:
Thing item = ThingMaker.MakeThing(MyDefOf.MyMod_CustomItem);
```

### Rules

- Fields must be `public static`.
- Field names must exactly match `defName` values in XML.
- Field types must match the Def type.
- Always include the static constructor calling `DefOfHelper.EnsureInitializedInCtor`.
- DefOf fields are populated during the loading sequence (before `StaticConstructorOnStartup`).
- If a referenced Def does not exist, the game logs an error but does not crash.

### MayRequireAttribute on DefOf Fields

For optional dependencies on other mods:

```csharp
[DefOf]
public static class MyDefOf
{
    // Only populated if the mod is loaded; null otherwise
    [MayRequire("othermod.packageid")]
    public static ThingDef OtherMod_SpecialItem;

    static MyDefOf()
    {
        DefOfHelper.EnsureInitializedInCtor(typeof(MyDefOf));
    }
}
```

---

## ThingComp Pattern

`ThingComp` is RimWorld's component-based architecture for attaching modular behavior to Things (items, buildings, pawns, plants). Every `ThingWithComps` can have multiple ThingComps.

### CompProperties (Data)

```csharp
using Verse;

namespace MyMod
{
    public class CompProperties_Shield : CompProperties
    {
        // Fields set from XML
        public float shieldRadius = 5f;
        public int rechargeTimeSeconds = 30;
        public bool blocksProjectiles = true;

        public CompProperties_Shield()
        {
            // IMPORTANT: set the compClass so RimWorld knows
            // which ThingComp to instantiate
            this.compClass = typeof(CompShield);
        }
    }
}
```

### ThingComp (Behavior)

```csharp
using RimWorld;
using UnityEngine;
using Verse;
using System.Collections.Generic;

namespace MyMod
{
    public class CompShield : ThingComp
    {
        // Typed access to properties
        public CompProperties_Shield Props =>
            (CompProperties_Shield)this.props;

        private int currentCharge;
        private bool isActive;

        // Called after the Thing spawns on a map
        public override void PostSpawnSetup(bool respawningAfterLoad)
        {
            base.PostSpawnSetup(respawningAfterLoad);
            if (!respawningAfterLoad)
            {
                currentCharge = 100;
                isActive = true;
            }
        }

        // Called when the Thing is despawned from a map
        public override void PostDeSpawn(Map map)
        {
            base.PostDeSpawn(map);
        }

        // Called every tick (use sparingly -- performance critical)
        public override void CompTick()
        {
            base.CompTick();
            if (!isActive && Find.TickManager.TicksGame % 60 == 0)
            {
                currentCharge++;
                if (currentCharge >= 100)
                    isActive = true;
            }
        }

        // Called every 250 ticks (preferred over CompTick for most uses)
        public override void CompTickRare()
        {
            base.CompTickRare();
        }

        // Called every 2000 ticks
        public override void CompTickLong()
        {
            base.CompTickLong();
        }

        // Save/load state
        public override void PostExposeData()
        {
            base.PostExposeData();
            Scribe_Values.Look(ref currentCharge, "currentCharge", 100);
            Scribe_Values.Look(ref isActive, "isActive", true);
        }

        // Add gizmo buttons when the Thing is selected
        public override IEnumerable<Gizmo> CompGetGizmosExtra()
        {
            foreach (var g in base.CompGetGizmosExtra())
                yield return g;

            yield return new Command_Toggle
            {
                defaultLabel = "Toggle Shield",
                defaultDesc = "Enable or disable the shield.",
                icon = ContentFinder<Texture2D>.Get("UI/ShieldIcon"),
                isActive = () => isActive,
                toggleAction = () => isActive = !isActive
            };
        }

        // Tooltip text shown in inspect pane
        public override string CompInspectStringExtra()
        {
            return $"Shield: {(isActive ? "Active" : "Recharging")} ({currentCharge}%)";
        }

        // Right-click float menu options
        public override IEnumerable<FloatMenuOption> CompFloatMenuOptions(
            Pawn selPawn)
        {
            yield return new FloatMenuOption("Interact with shield",
                () => { /* do something */ });
        }

        // Called when the Thing takes damage
        public override void PostPreApplyDamage(
            ref DamageInfo dinfo, out bool absorbed)
        {
            if (isActive && Props.blocksProjectiles)
            {
                absorbed = true;
                currentCharge -= (int)dinfo.Amount;
                if (currentCharge <= 0)
                {
                    isActive = false;
                    currentCharge = 0;
                }
                return;
            }
            absorbed = false;
        }

        // Custom rendering
        public override void PostDraw()
        {
            base.PostDraw();
            if (isActive)
            {
                // Draw shield effect
            }
        }
    }
}
```

### XML Registration

```xml
<ThingDef ParentName="BuildingBase">
  <defName>MyMod_ShieldedWall</defName>
  <label>shielded wall</label>
  <thingClass>ThingWithComps</thingClass>
  <!-- ... other fields ... -->
  <comps>
    <li Class="MyMod.CompProperties_Shield">
      <shieldRadius>8</shieldRadius>
      <rechargeTimeSeconds>60</rechargeTimeSeconds>
      <blocksProjectiles>true</blocksProjectiles>
    </li>
  </comps>
</ThingDef>
```

### Accessing Comps at Runtime

```csharp
// Get a comp from a Thing
CompShield shield = thing.TryGetComp<CompShield>();
if (shield != null)
{
    // Use the comp
}

// Check if a thing has a comp
bool hasShield = thing.TryGetComp<CompShield>() != null;
```

### Key Overridable Methods

| Method | When Called |
|---|---|
| `PostSpawnSetup(bool respawningAfterLoad)` | When thing appears on map |
| `PostDeSpawn(Map map)` | When thing leaves map |
| `CompTick()` | Every tick |
| `CompTickRare()` | Every 250 ticks |
| `CompTickLong()` | Every 2000 ticks |
| `PostExposeData()` | Save/load |
| `CompGetGizmosExtra()` | When thing is selected (gizmo buttons) |
| `CompInspectStringExtra()` | Inspect pane text |
| `CompFloatMenuOptions(Pawn)` | Right-click menu |
| `PostPreApplyDamage(ref DamageInfo, out bool)` | Before damage |
| `PostPostApplyDamage(DamageInfo, float)` | After damage |
| `PostDraw()` | Every frame (render) |
| `PostDrawExtraSelectionOverlays()` | When selected (render) |
| `CompGetWornGizmosExtra()` | For worn apparel gizmos |
| `Notify_Equipped(Pawn)` | When equipped |
| `Notify_Unequipped(Pawn)` | When unequipped |

---

## MapComponent, WorldComponent, GameComponent

Three levels of persistent data storage, similar to ThingComp but operating at broader scopes.

### MapComponent

One instance per map. Destroyed when the map is abandoned.

```csharp
using Verse;

namespace MyMod
{
    public class MyMapComponent : MapComponent
    {
        private int eventCounter;

        // Required constructor
        public MyMapComponent(Map map) : base(map) { }

        // Called after instance is created AND when loading
        public override void FinalizeInit()
        {
            base.FinalizeInit();
            // Safe to access map data here
            Log.Message($"Map component initialized for {map.uniqueID}");
        }

        // Called every tick
        public override void MapComponentTick()
        {
            base.MapComponentTick();
            // Runs every tick -- use modular checks for performance
            if (Find.TickManager.TicksGame % 2500 == 0)
            {
                eventCounter++;
            }
        }

        // Save/load
        public override void ExposeData()
        {
            base.ExposeData();
            Scribe_Values.Look(ref eventCounter, "eventCounter", 0);
        }

        // Drawing on the map
        public override void MapComponentUpdate()
        {
            base.MapComponentUpdate();
            // Runs every frame -- for rendering only
        }

        // Called when the map is generated
        public override void MapGenerated()
        {
            base.MapGenerated();
        }
    }
}
```

**Accessing:**

```csharp
MyMapComponent comp = map.GetComponent<MyMapComponent>();
// or from anywhere:
MyMapComponent comp = Find.CurrentMap.GetComponent<MyMapComponent>();
```

**XML Registration** (in a WorldObjectDef or ThingDef is not needed -- MapComponents are auto-discovered):

MapComponents are registered automatically if they exist in loaded assemblies. No XML registration needed.

### WorldComponent

One instance per world (save game). Persists across map changes.

```csharp
using RimWorld.Planet;
using Verse;

namespace MyMod
{
    public class MyWorldComponent : WorldComponent
    {
        private int globalScore;

        public MyWorldComponent(World world) : base(world) { }

        public override void FinalizeInit()
        {
            base.FinalizeInit();
        }

        public override void WorldComponentTick()
        {
            base.WorldComponentTick();
        }

        public override void ExposeData()
        {
            base.ExposeData();
            Scribe_Values.Look(ref globalScore, "globalScore", 0);
        }
    }
}
```

**Accessing:**

```csharp
MyWorldComponent comp = Find.World.GetComponent<MyWorldComponent>();
```

### GameComponent

One instance per game session. Created when starting a new game or loading. Broadest scope.

```csharp
using Verse;

namespace MyMod
{
    public class MyGameComponent : GameComponent
    {
        private int sessionData;

        public MyGameComponent(Game game) { }

        // Called when a new game is started (not on load)
        public override void StartedNewGame()
        {
            base.StartedNewGame();
            sessionData = 0;
        }

        // Called after loading a save
        public override void LoadedGame()
        {
            base.LoadedGame();
        }

        // Called after StartedNewGame or LoadedGame
        public override void FinalizeInit()
        {
            base.FinalizeInit();
        }

        public override void GameComponentTick()
        {
            base.GameComponentTick();
        }

        public override void ExposeData()
        {
            base.ExposeData();
            Scribe_Values.Look(ref sessionData, "sessionData", 0);
        }

        // Called when the game is about to be quit
        public override void GameComponentOnGUI()
        {
            base.GameComponentOnGUI();
        }
    }
}
```

**Accessing:**

```csharp
MyGameComponent comp = Current.Game.GetComponent<MyGameComponent>();
```

### Component Comparison

| Feature | MapComponent | WorldComponent | GameComponent |
|---|---|---|---|
| Scope | Per map | Per world/save | Per session |
| Constructor arg | `Map` | `World` | `Game` |
| Tick method | `MapComponentTick()` | `WorldComponentTick()` | `GameComponentTick()` |
| Access via | `map.GetComponent<T>()` | `Find.World.GetComponent<T>()` | `Current.Game.GetComponent<T>()` |
| Destroyed when | Map abandoned | World ended | Game closed |
| XML registration | Not needed | Not needed | Not needed |

---

## Gizmo System

Gizmos are the action buttons shown at the bottom of the screen when a Thing is selected.

### Command_Action (One-Shot Button)

```csharp
public override IEnumerable<Gizmo> GetGizmos()
{
    foreach (var g in base.GetGizmos())
        yield return g;

    yield return new Command_Action
    {
        defaultLabel = "Activate",
        defaultDesc = "Activate this device.",
        icon = ContentFinder<Texture2D>.Get("UI/Commands/Activate"),
        action = () =>
        {
            // Do something when clicked
            DoActivation();
        },
        // Optional: disable with reason
        disabled = !CanActivate(),
        disabledReason = "Cannot activate right now.",
        // Optional: hotkey
        hotKey = KeyBindingDefOf.Misc1,
        // Optional: grouping key (gizmos with same key are merged)
        groupKey = 123456,
    };
}
```

### Command_Toggle (On/Off Switch)

```csharp
yield return new Command_Toggle
{
    defaultLabel = "Auto-fire",
    defaultDesc = "Toggle automatic firing.",
    icon = ContentFinder<Texture2D>.Get("UI/Commands/AutoFire"),
    isActive = () => autoFireEnabled,
    toggleAction = () =>
    {
        autoFireEnabled = !autoFireEnabled;
    },
    hotKey = KeyBindingDefOf.Misc2,
};
```

### Command With Targeting

```csharp
yield return new Command_Action
{
    defaultLabel = "Target",
    action = () =>
    {
        // Enter targeting mode
        Find.Targeter.BeginTargeting(
            new TargetingParameters
            {
                canTargetPawns = true,
                canTargetBuildings = false,
            },
            (LocalTargetInfo target) =>
            {
                // Handle target selection
                if (target.Thing is Pawn pawn)
                    DoSomethingTo(pawn);
            });
    }
};
```

---

## Bill/Recipe System Hooks

### Custom Recipe Worker

```csharp
using System.Collections.Generic;
using RimWorld;
using Verse;

namespace MyMod
{
    public class RecipeWorker_Custom : RecipeWorker
    {
        // Called when the recipe is completed
        public override void ConsumeIngredient(
            Thing ingredient, RecipeDef recipe, Map map)
        {
            base.ConsumeIngredient(ingredient, recipe, map);
        }

        // Core recipe logic
        public override void Notify_IterationCompleted(
            Pawn billDoer, List<Thing> ingredients)
        {
            base.Notify_IterationCompleted(billDoer, ingredients);
            // Custom post-completion logic
        }

        // Check if the recipe can be done on a target
        public override bool AvailableOnNow(Thing thing, BodyPartRecord part = null)
        {
            return base.AvailableOnNow(thing, part);
        }
    }
}
```

```xml
<RecipeDef>
  <defName>MyMod_SpecialRecipe</defName>
  <workerClass>MyMod.RecipeWorker_Custom</workerClass>
  <!-- ... -->
</RecipeDef>
```

---

## Custom Designator

Designators are tools in the Architect tab that let players interact with map cells or things.

```csharp
using UnityEngine;
using Verse;

namespace MyMod
{
    public class Designator_MyAction : Designator
    {
        public Designator_MyAction()
        {
            this.defaultLabel = "My Action";
            this.defaultDesc = "Perform my action on a cell.";
            this.icon = ContentFinder<Texture2D>.Get("UI/Designators/MyAction");
            this.soundDragSustain = SoundDefOf.Designate_DragStandard;
            this.soundDragChanged = SoundDefOf.Designate_DragStandard_Changed;
            this.useMouseIcon = true;
        }

        public override AcceptanceReport CanDesignateCell(IntVec3 c)
        {
            if (!c.InBounds(Map))
                return false;
            if (c.Fogged(Map))
                return false;
            return true;
        }

        public override void DesignateSingleCell(IntVec3 c)
        {
            // Perform the action on this cell
        }

        public override void SelectedUpdate()
        {
            // Visual feedback while the designator is active
            GenDraw.DrawFieldEdges(
                new System.Collections.Generic.List<IntVec3> { UI.MouseCell() });
        }
    }
}
```

Register in XML via a DesignationCategoryDef or by patching an existing category.

---

## Custom PlaceWorker

PlaceWorkers control where buildings can be placed and provide visual feedback during placement.

```csharp
using System.Collections.Generic;
using UnityEngine;
using Verse;

namespace MyMod
{
    public class PlaceWorker_NearWater : PlaceWorker
    {
        // Validate placement location
        public override AcceptanceReport AllowsPlacing(
            BuildableDef checkingDef, IntVec3 loc, Rot4 rot, Map map,
            Thing thingToIgnore = null, Thing thing = null)
        {
            // Check if any adjacent cell has water
            foreach (IntVec3 adj in GenAdj.CellsAdjacent8Way(
                loc, rot, checkingDef.Size))
            {
                if (adj.InBounds(map) && adj.GetTerrain(map).IsWater)
                    return true;
            }
            return "Must be placed adjacent to water.";
        }

        // Draw visual guides during placement
        public override void DrawGhost(
            ThingDef def, IntVec3 center, Rot4 rot,
            Color ghostCol, Thing thing = null)
        {
            // Draw water-adjacent cells
            GenDraw.DrawFieldEdges(
                FindWaterCells(center, Find.CurrentMap));
        }

        private List<IntVec3> FindWaterCells(IntVec3 center, Map map)
        {
            var cells = new List<IntVec3>();
            foreach (IntVec3 c in GenRadial.RadialCellsAround(center, 5f, true))
            {
                if (c.InBounds(map) && c.GetTerrain(map).IsWater)
                    cells.Add(c);
            }
            return cells;
        }
    }
}
```

```xml
<ThingDef ParentName="BuildingBase">
  <defName>MyMod_WaterBuilding</defName>
  <placeWorkers>
    <li>MyMod.PlaceWorker_NearWater</li>
  </placeWorkers>
  <!-- ... -->
</ThingDef>
```

---

## DefModExtension

`DefModExtension` lets you attach custom data to any Def without subclassing it.

```csharp
using Verse;

namespace MyMod
{
    public class MyModExtension : DefModExtension
    {
        public float customValue = 1.0f;
        public string customTag = "";
        public bool isSpecial = false;
    }
}
```

```xml
<ThingDef ParentName="ResourceBase">
  <defName>Steel</defName>
  <!-- Add via modExtensions or PatchOperationAddModExtension -->
  <modExtensions>
    <li Class="MyMod.MyModExtension">
      <customValue>2.5</customValue>
      <customTag>metal</customTag>
      <isSpecial>true</isSpecial>
    </li>
  </modExtensions>
</ThingDef>
```

```csharp
// Access at runtime
var ext = thingDef.GetModExtension<MyModExtension>();
if (ext != null && ext.isSpecial)
{
    float val = ext.customValue;
}

// Check existence
bool has = thingDef.HasModExtension<MyModExtension>();
```

---

## ExposeData and Serialization

The IExposable interface and ExposeData method are the backbone of RimWorld's save/load system.

### Scribe Methods Reference

```csharp
public override void ExposeData()
{
    base.ExposeData();

    // Primitives, strings, enums, vectors, colors
    Scribe_Values.Look(ref myInt, "myInt", 0);
    Scribe_Values.Look(ref myFloat, "myFloat", 1.0f);
    Scribe_Values.Look(ref myBool, "myBool", false);
    Scribe_Values.Look(ref myString, "myString", "default");
    Scribe_Values.Look(ref myEnum, "myEnum", MyEnum.Default);
    Scribe_Values.Look(ref myVec, "myVec", IntVec3.Zero);
    Scribe_Values.Look(ref myColor, "myColor", Color.white);

    // Def references
    Scribe_Defs.Look(ref myThingDef, "myThingDef");
    Scribe_Defs.Look(ref myHediffDef, "myHediffDef");

    // References to things already in the save (ILoadReferenceable)
    Scribe_References.Look(ref myPawn, "myPawn");
    Scribe_References.Look(ref myThing, "myThing");

    // Deep-save (IExposable objects serialized inline)
    Scribe_Deep.Look(ref myCustomObject, "myCustomObject");

    // Target info
    Scribe_TargetInfo.Look(ref myTarget, "myTarget");

    // Collections
    Scribe_Collections.Look(ref myIntList, "myIntList", LookMode.Value);
    Scribe_Collections.Look(ref myThingList, "myThingList", LookMode.Reference);
    Scribe_Collections.Look(ref myDeepList, "myDeepList", LookMode.Deep);
    Scribe_Collections.Look(ref myDict, "myDict",
        LookMode.Value, LookMode.Reference);
}
```

### LookMode Enum

| Mode | Use For |
|---|---|
| `LookMode.Value` | Primitives, strings, enums |
| `LookMode.Reference` | ILoadReferenceable objects (Pawn, Thing, etc.) |
| `LookMode.Deep` | IExposable objects serialized inline |
| `LookMode.Def` | Def references |
| `LookMode.TargetInfo` | LocalTargetInfo, GlobalTargetInfo |
| `LookMode.Undefined` | Default/error state |

### Scribe.mode Check

During `ExposeData`, you can check `Scribe.mode` to handle save vs load differently:

```csharp
public override void ExposeData()
{
    base.ExposeData();
    Scribe_Values.Look(ref myField, "myField");

    if (Scribe.mode == LoadSaveMode.PostLoadInit)
    {
        // Runs after all references are resolved
        // Safe to access referenced objects
        RecalculateDerivedData();
    }
}
```

---

## Logging and Debugging

### Verse.Log

```csharp
// Standard log message (white in console)
Log.Message("[MyMod] Something happened");

// Warning (yellow)
Log.Warning("[MyMod] This might be a problem");

// Error (red, also shown as in-game notification)
Log.Error("[MyMod] Something went wrong!");

// Error once (same error logged only once per session)
Log.ErrorOnce("[MyMod] Recurring issue", 12345);

// Conditional logging for development
#if DEBUG
Log.Message("[MyMod][Debug] Detailed info");
#endif
```

### Dev Mode Tools

```csharp
// Check if dev mode is enabled
if (Prefs.DevMode)
{
    // Show debug info
}

// Register a debug action (appears in Dev Mode menu)
// Done via DebugActionAttribute
[DebugAction("MyMod", "Do Debug Thing", actionType = DebugActionType.Action)]
private static void DebugDoThing()
{
    Log.Message("Debug action executed!");
}
```
