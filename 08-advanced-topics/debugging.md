# Debugging Techniques

This guide covers all debugging tools and techniques available for RimWorld mod development, from built-in development mode features to external debuggers and decompilers.

## Development Mode

Development mode is enabled through **Options > Development mode** in the game menu. It provides access to debug tools, an output log, and various inspector panels.

### Enabling Development Mode

1. Open the **Options** menu from the main menu or in-game
2. Check **Development mode**
3. A toolbar appears at the top of the screen with debug menus

### Development Mode Toolbar

The toolbar provides these menus:

| Menu | Purpose |
|---|---|
| **Debug actions** | Execute game actions (spawn items, trigger events, etc.) |
| **Debug logging** | Toggle verbose logging for specific systems |
| **Debug tools** | Interactive tools that work by clicking on the map |
| **Inspector** | Examine game objects and their state |
| **God mode** | Toggle invulnerability and instant build |
| **Open log** | View the output log window |

## Debug Actions

The debug actions menu lets you trigger game events and manipulate game state directly. A search bar at the top filters actions, which is essential given the hundreds of available entries.

### Common Debug Actions for Mod Development

```
Spawn...             -- Spawn any item, pawn, or thing by def
Incident...          -- Trigger any incident (raids, events)
Execute...           -- Run arbitrary game logic
Set Faction...       -- Change pawn faction
Apply Damage...      -- Damage a pawn in specific ways
Add Hediff...        -- Add health conditions
Set Skill Level...   -- Modify pawn skills
Trigger Mental State  -- Force mental breaks
```

### Custom Debug Actions

You can register your own debug actions using the `[DebugAction]` attribute:

```csharp
public static class MyDebugActions
{
    [DebugAction("MyMod", "Reset All States", actionType = DebugActionType.Action,
        allowedGameStates = AllowedGameStates.PlayingOnMap)]
    public static void ResetAllStates()
    {
        // Your debug logic here
        foreach (var pawn in Find.CurrentMap.mapPawns.FreeColonists)
        {
            // Reset mod state for each pawn
        }
        Messages.Message("All states reset.", MessageTypeDefOf.NeutralEvent);
    }

    [DebugAction("MyMod", "Dump Cache", actionType = DebugActionType.Action,
        allowedGameStates = AllowedGameStates.PlayingOnMap)]
    public static void DumpCache()
    {
        // Dump internal state for inspection
        Log.Message("Cache contents: ...");
    }
}
```

### Debug Tool Actions

Debug tools require clicking on the map to select a target:

```csharp
[DebugAction("MyMod", "Inspect Thing", actionType = DebugActionType.ToolMap,
    allowedGameStates = AllowedGameStates.PlayingOnMap)]
public static void InspectThing()
{
    // This method is called when you click on a map cell
    foreach (var thing in Find.CurrentMap.thingGrid.ThingsAt(UI.MouseCell()))
    {
        Log.Message($"Thing: {thing.def.defName}, Position: {thing.Position}");
    }
}
```

## Logging

### Verse.Log Methods

RimWorld provides several logging levels through the `Verse.Log` class:

```csharp
// Informational message -- shown in log, no visual indicator
Log.Message("Something happened");

// Warning -- yellow in log
Log.Warning("Something unexpected but non-fatal");

// Error -- red in log, triggers "pause on error" if enabled
Log.Error("Something went wrong");

// Error that only fires once per key (avoids log spam)
Log.ErrorOnce("Repeated problem", hashKey);

// Verbose message -- only shown when Prefs.LogVerbose is true
// (No built-in method; implement yourself)
if (Prefs.LogVerbose)
    Log.Message("[MyMod] Verbose: detail here");
```

### Mod Logger Pattern

Create a centralized logger with a tag prefix to make your messages easy to filter:

```csharp
public static class Logger
{
    private const string Tag = "[MyMod]";

    public static void Message(object msg) => Log.Message($"{Tag} {msg}");
    public static void Warning(object msg) => Log.Warning($"{Tag} {msg}");
    public static void Error(object msg)   => Log.Error($"{Tag} {msg}");

    public static void Debug(object msg)
    {
        if (Prefs.LogVerbose)
            Log.Message($"{Tag} {msg}");
    }

    public static void ErrorOnce(object msg, int key)
    {
        Log.ErrorOnce($"{Tag} {msg}", key);
    }
}
```

### Understanding Stack Traces

Stack traces are read from top to bottom. The exception type and message appear first, followed by the call chain that led to it:

```
System.NullReferenceException: Object reference not set to an instance of an object
  at MyMod.MyClass.DoSomething (Verse.Pawn pawn) [0x00012] in MyClass.cs:42
  at MyMod.MyPatch.Postfix (Verse.Pawn __instance) [0x00005] in MyPatch.cs:15
  at (wrapper dynamic-method) RimWorld.Pawn_InteractionsTracker.TryInteractWith_Patch1 ...
```

Key information:
- **Line 1:** The exception type -- `NullReferenceException` is the most common (98% of reported errors)
- **Line 2:** The exact method and line number where the error occurred
- **Subsequent lines:** The call chain, showing what called what
- **`_Patch` suffix:** Indicates a Harmony-patched method

### Pause on Error

When **Pause on Error** is enabled in development mode, the game pauses whenever `Log.Error` is called. This is invaluable during development but should be disabled for user-facing builds to avoid disrupting gameplay.

### Log Window Features

The output log window (opened via the debug toolbar or by pressing the backtick key) provides:

- **Filtering** by message type (messages, warnings, errors)
- **Copy** individual messages or the entire log
- **Stack trace** expansion for error messages
- **Clear** to reset the log

## Debug Inspector

The debug inspector allows you to examine game objects by hovering over them on the map. It shows:

- Thing def and label
- Position and cell contents
- Health state (for pawns)
- Active jobs and mental states
- Needs and capacities
- Attached comps and their values

### Using the Inspector for Mod Development

Enable the inspector from the debug toolbar, then hover over things on the map. For custom data, override `GetInspectString()`:

```csharp
public class Building_MyThing : Building
{
    private int _processedCount;
    private float _efficiency;

    public override string GetInspectString()
    {
        var sb = new StringBuilder(base.GetInspectString());
        if (sb.Length > 0) sb.AppendLine();
        sb.AppendLine($"Processed: {_processedCount}");
        sb.AppendLine($"Efficiency: {_efficiency:P0}");
        return sb.ToString().TrimEndNewlines();
    }
}
```

## God Mode

God mode (toggled from the debug toolbar) provides:

- **Instant building** -- structures complete immediately without resources
- **No resource cost** -- building and crafting consume no materials
- **Full map visibility** -- fog of war is removed

This is useful for quickly setting up test scenarios without needing to gather resources or wait for construction.

## Debug Drawing (GenDraw)

`GenDraw` provides methods for visual debugging overlays on the map:

```csharp
// Draw colored edges around cells
GenDraw.DrawFieldEdges(cellList, Color.red);

// Draw a line between two positions
GenDraw.DrawLineBetween(posA.ToVector3(), posB.ToVector3());

// Draw a targeting line
GenDraw.DrawTargetHighlight(target);

// Draw a radius ring
GenDraw.DrawRadiusRing(center, radius);

// Draw a filled circle on the map
GenDraw.DrawCircleOutline(center.ToVector3(), radius);
```

### Using Debug Drawing in Custom Code

```csharp
// Draw debug overlay every frame when in dev mode
public override void DrawExtraSelectionOverlays()
{
    base.DrawExtraSelectionOverlays();

    if (!Prefs.DevMode) return;

    // Show search radius
    GenDraw.DrawRadiusRing(Position, SearchRadius);

    // Highlight connected things
    foreach (var connected in GetConnectedThings())
    {
        GenDraw.DrawLineBetween(
            this.DrawPos,
            connected.DrawPos,
            SimpleColor.Blue
        );
    }

    // Show affected cells
    var affectedCells = GetAffectedCells().ToList();
    GenDraw.DrawFieldEdges(affectedCells, Color.green);
}
```

## Decompiling Game Code

### ILSpy (Recommended)

[ILSpy](https://github.com/icsharpcode/ILSpy) is the recommended decompiler for RimWorld modding. It has limited support by Microsoft and is the best-maintained option.

**Setup:**

1. Download the latest release from [GitHub](https://github.com/icsharpcode/ILSpy/releases)
2. Open the RimWorld assembly: `<RimWorld>/RimWorldWin64_Data/Managed/Assembly-CSharp.dll`
3. The full class tree appears in the left panel
4. Use Ctrl+F to search for classes, methods, or strings

**Key assemblies to load:**

| Assembly | Contents |
|---|---|
| `Assembly-CSharp.dll` | All RimWorld and Verse game code |
| `UnityEngine.CoreModule.dll` | Unity engine types |
| `0Harmony.dll` | Harmony library (if debugging patches) |
| Your mod's `.dll` | Your compiled mod code |

**Tips:**

- Press F5 or navigate the tree to find classes
- Right-click methods to analyze callers and callees
- Use "Analyze" to find all references to a type or method
- Export decompiled source to a folder for full-text search

### dnSpyEx

[dnSpyEx](https://github.com/dnSpyEx/dnSpy) is a fork of the abandoned dnSpy. Its UI resembles Visual Studio and it doubles as a debugger, but it can struggle with compiler-generated code.

**When to use dnSpy over ILSpy:**

- When you need to set breakpoints in game code
- When you need live debugging (attach to running process)
- When you want to modify IL at runtime for experiments

**Limitations:**

- Can fail to decompile compiler-generated classes (lambdas, async state machines)
- The original dnSpy project was abandoned; use the dnSpyEx fork

### Recommended Settings for Decompilers

Enable these in your decompiler for better readability:

- **Show hidden compiler generated types and methods** -- essential for understanding lambdas and iterator methods
- **Show IL alongside C#** -- useful for understanding Harmony transpilers
- **Show member types** -- helps distinguish overloads

## Debugging with an IDE

### Setting Up Doorstop for Debugging

[Rimworld-Doorstop](https://github.com/pardeike/Rimworld-Doorstop) enables attaching C# debuggers (dnSpyEx, Rider, Visual Studio) to RimWorld.

**Windows setup:**

1. Download [Unity Doorstop v4.4.0](https://github.com/NeighTools/UnityDoorstop/releases)
2. Place `winhttp.dll` and `doorstop_config.ini` beside `RimWorldWin64.exe`
3. Download `Doorstop.dll` from the Rimworld-Doorstop releases
4. Place `Doorstop.dll` in the same directory
5. Edit `doorstop_config.ini`:
   ```ini
   debug_enabled=true
   debug_address=127.0.0.1:56000
   debug_suspend=false
   ```
6. Build your mod in **Debug** configuration so `.pdb` files are generated

**Attaching debuggers:**

| Debugger | Steps |
|---|---|
| **dnSpyEx** | Debug > Start Debugging > Unity > address `127.0.0.1:56000` |
| **JetBrains Rider** | Run > Attach to Unity Process > enter host/port |
| **Visual Studio** | Debug > Attach to Process > Mono debug port |

**Critical requirement:** Your mod must be built in Debug configuration so that `.pdb` symbol files exist alongside the DLLs. Without symbols, breakpoints will not bind.

### Hot-Reload with Doorstop

Doorstop supports hot-reloading methods marked with `[Reloadable]`:

```csharp
[Reloadable]
public class MyPatch
{
    [HarmonyPostfix]
    public static void Postfix(Pawn __instance)
    {
        // Modify this code and rebuild -- Doorstop reloads it
        Log.Message($"Postfix fired for {__instance.Name}");
    }
}
```

Changes to methods in classes marked `[Reloadable]` take effect when the DLL is rebuilt, without restarting the game.

### Legacy Approach: Unity Debug Player

For RimWorld versions before Doorstop was available, or as an alternative approach:

1. Check `UnityPlayer.dll` properties to find the Unity version
2. Download matching Unity Editor from the Unity archive
3. Extract debug files from `Variations/win64_development_mono/Data`
4. Copy contents to `RimWorldWin64_Data`
5. Replace `UnityPlayer.dll` and `WindowsPlayer.exe` (rename to `RimWorldWin64.exe`)
6. Add `player-connection-debug=1` to `boot.config`

**Note:** Always back up the game folder before modifying game files. The debug player runs significantly slower than the release build.

## Common Error Messages

### NullReferenceException

The most common error. Something is `null` that should not be:

```
System.NullReferenceException: Object reference not set to an instance of an object
```

**Common causes in RimWorld mods:**

- Accessing a pawn that has been destroyed or despawned
- Referencing a Def that does not exist (typo in defName)
- Using `Find.CurrentMap` when no map is loaded (e.g., during world generation)
- Accessing `pawn.jobs.curJob` when the pawn has no job
- ThingComp is null because the def does not include that comp

**Debugging approach:**

1. Read the stack trace to find the exact line
2. Identify which variable on that line could be null
3. Add null checks or trace the initialization path

### MissingMethodException

```
System.MissingMethodException: Method not found: 'Void RimWorld.SomeClass.SomeMethod()'
```

**Cause:** Your mod was compiled against a different game version than the one running. The method signature has changed.

**Fix:** Rebuild against the correct `Krafs.Rimworld.Ref` version. For multi-version support, use conditional compilation.

### TypeLoadException

```
System.TypeLoadException: Could not load type 'SomeType' from assembly 'SomeMod'
```

**Cause:** A dependency DLL is missing or the wrong version. Common with Harmony version mismatches.

### Harmony Patch Errors

```
HarmonyLib.HarmonyException: Patching exception in method Void RimWorld.X.Y()
```

**Cause:** The target method signature does not match the patch parameters. Check parameter names and types match the target method exactly (including `__instance`, `__result`, `___fieldName`).

### XML Errors

```
Could not resolve cross-reference: No Verse.ThingDef named MyMod_InvalidDef found
```

**Cause:** A Def references another Def by name that does not exist. Check for typos in `defName` references.

## Community Debug Tools

### Better Log

Adds colors, filters, and formatting improvements to the output log, making it easier to parse large logs during development.

### Visual Exceptions

By pardeike (the Harmony author). Automatically shows all exceptions in a dedicated tab, with each exception decoded to identify the exact mods in the stack trace. Essential for diagnosing mod conflicts.

### TDBug

A collection of debug and development tools by alextd that extends the built-in debug capabilities with additional inspection and manipulation features.

### Dub's Performance Analyzer

While primarily a profiling tool, Dub's Analyzer is also useful for debugging performance-related issues. See the [Performance](./performance.md) guide for details.

## Debugging Checklist

When tracking down a bug in your mod:

1. **Enable development mode** and check the output log for errors
2. **Read the stack trace** -- identify the exact file and line number
3. **Add `Log.Message` calls** around the suspected area to trace execution flow
4. **Check for null values** -- the most common issue
5. **Verify def names** -- cross-reference XML defNames with code references
6. **Test with minimal mods** -- disable other mods to rule out conflicts
7. **Decompile the target** -- use ILSpy to verify the method signature you are patching
8. **Use debug actions** -- create custom debug actions to reproduce the issue on demand
9. **Attach a debugger** -- for complex issues, use Doorstop and set breakpoints
10. **Check Harmony patches** -- use `Harmony.GetAllPatchedMethods()` to see what is patched
