# Mod Compatibility

This guide covers techniques for making your RimWorld mod compatible with other mods, including runtime detection, soft dependencies, Harmony patch conflict management, and XML conditional loading.

## Detecting Other Mods at Runtime

### ModsConfig Checks

`ModsConfig` provides checks for DLC activation. These are the most reliable way to check for official DLC:

```csharp
// Check for official DLC
if (ModsConfig.BiotechActive)
{
    // Biotech-specific code -- xenotypes, genes, etc.
}

if (ModsConfig.IdeologyActive)
{
    // Ideology-specific code -- ideo, precepts, etc.
}

if (ModsConfig.RoyaltyActive)
{
    // Royalty-specific code -- psycasts, titles, etc.
}

if (ModsConfig.AnomalyActive)
{
    // Anomaly-specific code
}
```

### ModLister for Third-Party Mods

Use `ModLister` to check if any mod (including third-party) is active:

```csharp
// Check by mod name (less reliable -- name can change)
bool hasCE = ModLister.HasActiveModWithName("Combat Extended");

// Check by packageId (more reliable -- stable identifier)
bool hasCE = ModsConfig.IsActive("CETeam.CombatExtended");

// Check for any mod matching a condition
bool hasVEF = LoadedModManager.RunningMods
    .Any(m => m.PackageId == "OskarPotocki.VanillaExpandedFramework".ToLower());
```

### ModsConfig.IsActive

The preferred method for checking third-party mod presence:

```csharp
public static class ModDetection
{
    // Cache results at startup -- mod list does not change during gameplay
    public static readonly bool CombatExtendedLoaded =
        ModsConfig.IsActive("CETeam.CombatExtended");

    public static readonly bool VanillaExpandedLoaded =
        ModsConfig.IsActive("OskarPotocki.VanillaExpandedFramework");

    public static readonly bool MultipayerLoaded =
        ModsConfig.IsActive("rwmt.Multiplayer");

    public static readonly bool HugsLibLoaded =
        ModsConfig.IsActive("UnlimitedHugs.HugsLib");
}
```

**Important:** Package IDs in `ModsConfig.IsActive` are case-insensitive. The check includes the `packageId` from the mod's `About.xml`.

### LoadedModManager.RunningMods

For more detailed inspection of loaded mods:

```csharp
// Iterate all running mods
foreach (var mod in LoadedModManager.RunningMods)
{
    Log.Message($"Mod: {mod.Name}, PackageId: {mod.PackageId}");

    // Access mod settings
    var modContentPack = mod; // ModContentPack
    string modDir = modContentPack.RootDir;
}
```

## Soft Dependencies Pattern

A soft dependency is a mod that enhances your mod when present, but is not required. The key challenge is referencing types from a mod that may not be loaded.

### Using Reflection for Soft Dependencies

```csharp
[StaticConstructorOnStartup]
public static class SoftDependencyInit
{
    static SoftDependencyInit()
    {
        if (ModsConfig.IsActive("CETeam.CombatExtended"))
        {
            InitCombatExtendedCompat();
        }
    }

    private static void InitCombatExtendedCompat()
    {
        // Use reflection to access CE types without compile-time dependency
        var ceAmmoType = AccessTools.TypeByName("CombatExtended.AmmoSetDef");
        if (ceAmmoType != null)
        {
            // Apply compatibility patches
            var harmony = new Harmony("mymod.cecompat");
            var targetMethod = AccessTools.Method(ceAmmoType, "SomeMethod");
            harmony.Patch(targetMethod, postfix: new HarmonyMethod(
                typeof(SoftDependencyInit), nameof(CEPostfix)));
        }
    }

    public static void CEPostfix(object __instance)
    {
        // Postfix using object instead of specific CE type
    }
}
```

### Using Separate Assemblies

A cleaner approach is to put compatibility code in a separate assembly that is only loaded when the dependency is present:

```
MyMod/
  Assemblies/
    MyMod.dll              -- main mod, no CE reference
    MyMod.CECompat.dll     -- references CE, only loaded if CE is present
```

```csharp
// In MyMod.dll -- load compat assembly dynamically
[StaticConstructorOnStartup]
public static class CompatLoader
{
    static CompatLoader()
    {
        if (ModsConfig.IsActive("CETeam.CombatExtended"))
        {
            try
            {
                // CE compat assembly references CE types directly
                var asm = Assembly.LoadFrom(
                    Path.Combine(ModContentPack.RootDir, "Assemblies", "MyMod.CECompat.dll"));
                var initType = asm.GetType("MyMod.CECompat.Initializer");
                var initMethod = initType.GetMethod("Initialize");
                initMethod.Invoke(null, null);
            }
            catch (Exception ex)
            {
                Log.Error($"[MyMod] Failed to load CE compat: {ex}");
            }
        }
    }
}
```

### Using Conditional Compilation

When the soft dependency is a build-time choice:

```csharp
#if CE_COMPAT
using CombatExtended;
#endif

public class MyProjectile : Bullet
{
    #if CE_COMPAT
    protected override void Impact(Thing hitThing, bool blockedByShield = false)
    #else
    protected override void Impact(Thing hitThing)
    #endif
    {
        base.Impact(hitThing);
        // Custom impact logic
    }
}
```

## Harmony Patch Ordering and Conflicts

### How Harmony Ordering Works

Harmony patches from multiple mods coexist on the same method. The execution order is:

1. All **Prefix** patches (by priority, high to low)
2. The **original method** (possibly modified by transpilers)
3. All **Postfix** patches (by priority, high to low)
4. All **Finalizer** patches

### Priority Constants

```csharp
// Built-in priority levels
Priority.First    = 0    // Runs first (highest priority)
Priority.VeryHigh = 100
Priority.High     = 200
Priority.AboveNormal = 300
Priority.Normal   = 400  // Default
Priority.BelowNormal = 500
Priority.Low      = 600
Priority.VeryLow  = 700
Priority.Last     = 800  // Runs last (lowest priority)
```

### Setting Priority

```csharp
[HarmonyPatch(typeof(Pawn), nameof(Pawn.Tick))]
public static class MyPatch
{
    [HarmonyPostfix]
    [HarmonyPriority(Priority.Low)] // run after most other postfixes
    public static void Postfix(Pawn __instance)
    {
        // ...
    }
}
```

### Before/After Annotations

Specify execution order relative to specific other mods:

```csharp
[HarmonyPatch(typeof(Pawn_InteractionsTracker), nameof(Pawn_InteractionsTracker.TryInteractWith))]
public static class InteractionPatch
{
    [HarmonyPostfix]
    [HarmonyAfter("CETeam.CombatExtended")]  // run after CE's patches
    [HarmonyBefore("myothermod.id")]          // run before this mod's patches
    public static void Postfix(Pawn __instance, Pawn recipient, ref bool __result)
    {
        // ...
    }
}

// These can also be applied at class level
[HarmonyPatch(typeof(SomeClass), "SomeMethod")]
[HarmonyAfter("othermod.id")]
public static class MyPatch
{
    // All patches in this class run after "othermod.id"
}
```

### Conflict Prevention Best Practices

1. **Prefer Postfix over Prefix** -- postfixes always run and do not skip other patches
2. **Never return false from Prefix unless necessary** -- it skips ALL subsequent prefixes and the original method
3. **Use __result by ref, not by replacing** -- modify the result instead of overwriting it entirely
4. **Use Transpiler sparingly** -- transpilers modify IL directly and are the most conflict-prone
5. **Use Finalizer for guaranteed execution** -- runs even if exceptions occur

```csharp
// BAD: Prefix that skips original -- breaks other mods
[HarmonyPrefix]
public static bool Prefix()
{
    DoMyThing();
    return false; // skips everything else
}

// GOOD: Postfix that modifies result -- compatible
[HarmonyPostfix]
public static void Postfix(ref float __result)
{
    __result *= 1.5f; // modify, not replace
}
```

## Conditional Harmony Patches

Apply patches only when certain conditions are met:

```csharp
[StaticConstructorOnStartup]
public static class ConditionalPatches
{
    static ConditionalPatches()
    {
        var harmony = new Harmony("mymod.main");

        // Always apply core patches
        harmony.PatchAll();

        // Conditionally apply compatibility patches
        if (ModsConfig.IsActive("CETeam.CombatExtended"))
        {
            harmony.Patch(
                original: AccessTools.Method(
                    AccessTools.TypeByName("CombatExtended.Verb_LaunchProjectileCE"),
                    "TryCastShot"),
                postfix: new HarmonyMethod(typeof(CEPatches), nameof(CEPatches.TryCastShotPostfix))
            );
        }

        if (ModsConfig.IdeologyActive)
        {
            harmony.Patch(
                original: AccessTools.Method(typeof(RimWorld.Ideo), "RecacheColonistBelieverCount"),
                postfix: new HarmonyMethod(typeof(IdeoPatches), nameof(IdeoPatches.RecachePostfix))
            );
        }
    }
}
```

### Using HarmonyPatchAll with Conditional Classes

```csharp
// Use PrepareMethod to conditionally skip entire patch classes
[HarmonyPatch(typeof(SomeClass), "SomeMethod")]
public static class OptionalPatch
{
    // If Prepare returns false, the entire patch class is skipped
    public static bool Prepare()
    {
        return ModsConfig.IsActive("some.other.mod");
    }

    [HarmonyPostfix]
    public static void Postfix()
    {
        // Only applied if Prepare() returned true
    }
}
```

## About.xml Dependency Declaration

### Hard Dependencies

```xml
<ModMetaData>
    <name>My Mod</name>
    <packageId>author.mymod</packageId>
    <supportedVersions>
        <li>1.5</li>
        <li>1.6</li>
    </supportedVersions>

    <!-- Hard dependencies: mod will not load without these -->
    <modDependencies>
        <li>
            <packageId>brrainz.harmony</packageId>
            <displayName>Harmony</displayName>
        </li>
    </modDependencies>

    <!-- Load order: ensure dependencies load first -->
    <loadAfter>
        <li>brrainz.harmony</li>
        <li>ludeon.rimworld</li>
    </loadAfter>
</ModMetaData>
```

### Soft Dependencies (Load Order Only)

```xml
<ModMetaData>
    <!-- Soft dependency: works with or without, but if present, load after it -->
    <loadAfter>
        <li>CETeam.CombatExtended</li>
        <li>OskarPotocki.VanillaExpandedFramework</li>
    </loadAfter>

    <!-- If your mod should load before another -->
    <loadBefore>
        <li>somemod.thatdependsonus</li>
    </loadBefore>

    <!-- Declare known incompatibilities -->
    <incompatibleWith>
        <li>otherauthor.incompatiblemod</li>
    </incompatibleWith>
</ModMetaData>
```

## XML Patch Conditional Loading (PatchOperationFindMod)

### Basic PatchOperationFindMod

Apply XML patches only when another mod is present:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Patch>
    <Operation Class="PatchOperationFindMod">
        <mods>
            <li>Combat Extended</li>
        </mods>
        <!-- Applied when CE IS present -->
        <match Class="PatchOperationAdd">
            <xpath>Defs/ThingDef[defName="MyWeapon"]/comps</xpath>
            <value>
                <li Class="CombatExtended.CompProperties_AmmoUser">
                    <magazineSize>30</magazineSize>
                </li>
            </value>
        </match>
        <!-- Applied when CE is NOT present (optional) -->
        <nomatch Class="PatchOperationSequence">
            <success>Always</success>
            <operations>
                <li Class="PatchOperationAdd">
                    <xpath>Defs/ThingDef[defName="MyWeapon"]/comps</xpath>
                    <value>
                        <li Class="CompProperties_Refuelable">
                            <fuelCapacity>30</fuelCapacity>
                        </li>
                    </value>
                </li>
            </operations>
        </nomatch>
    </Operation>
</Patch>
```

### Multiple Mod Checks

```xml
<Operation Class="PatchOperationFindMod">
    <mods>
        <!-- OR logic: matches if ANY of these mods are active -->
        <li>Combat Extended</li>
        <li>Combat Extended - Guns</li>
    </mods>
    <match Class="PatchOperationSequence">
        <success>Always</success>
        <operations>
            <!-- Multiple patches when CE is found -->
            <li Class="PatchOperationReplace">
                <xpath>Defs/ThingDef[defName="MyWeapon"]/statBases/RangedWeapon_DamageMultiplier</xpath>
                <value>
                    <RangedWeapon_DamageMultiplier>0.8</RangedWeapon_DamageMultiplier>
                </value>
            </li>
        </operations>
    </match>
</Operation>
```

### PatchOperationSequence

Run multiple patch operations in sequence. If any fails, subsequent operations are skipped (unless `success` is set to `Always`):

```xml
<Operation Class="PatchOperationSequence">
    <success>Always</success>  <!-- Continue even if individual ops fail -->
    <operations>
        <li Class="PatchOperationTest">
            <xpath>Defs/ThingDef[defName="MyThing"]</xpath>
        </li>
        <li Class="PatchOperationAdd">
            <xpath>Defs/ThingDef[defName="MyThing"]/comps</xpath>
            <value>
                <li Class="MyMod.CompProperties_Custom" />
            </value>
        </li>
    </operations>
</Operation>
```

### All PatchOperation Types

| Operation | Purpose |
|---|---|
| `PatchOperationAdd` | Add child nodes to a selected element |
| `PatchOperationInsert` | Add sibling nodes to a selected element |
| `PatchOperationRemove` | Remove a selected node |
| `PatchOperationReplace` | Replace a selected node entirely |
| `PatchOperationAttributeAdd` | Add attribute (only if absent) |
| `PatchOperationAttributeSet` | Add or overwrite attribute value |
| `PatchOperationAttributeRemove` | Remove an attribute |
| `PatchOperationAddModExtension` | Add ModExtension elements |
| `PatchOperationSetName` | Rename a node |
| `PatchOperationSequence` | Run operations in sequence |
| `PatchOperationTest` | Test if an xpath matches (no modification) |
| `PatchOperationFindMod` | Conditional execution based on mod presence |

## LoadFolders.xml Conditional Loading

### Conditional Folders by Mod Presence

`LoadFolders.xml` supports `IfModActive` and `IfModNotActive` attributes:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<loadFolders>
    <v1.5>
        <li>Common</li>
        <li>1.5</li>
        <li IfModActive="Ludeon.Rimworld.Royalty">Royalty</li>
        <li IfModActive="CETeam.CombatExtended">CE</li>
        <li IfModNotActive="CETeam.CombatExtended">NoCE</li>
    </v1.5>
    <v1.6>
        <li>Common</li>
        <li>1.6</li>
        <li IfModActive="Ludeon.Rimworld.Royalty">Royalty</li>
        <li IfModActive="CETeam.CombatExtended">CE</li>
    </v1.6>
</loadFolders>
```

This allows you to include entirely different Defs, Patches, and even Assemblies based on which mods are loaded.

### Folder Structure Example

```
MyMod/
  About/
    About.xml
  LoadFolders.xml
  Common/
    Defs/
      BaseDefs.xml          -- loaded for all configurations
    Textures/
  1.5/
    Assemblies/
      MyMod.dll
  1.6/
    Assemblies/
      MyMod.dll
  CE/
    Defs/
      CE_WeaponPatches.xml  -- only loaded when CE is present
    Patches/
      CE_Compatibility.xml
  NoCE/
    Defs/
      Vanilla_WeaponDefs.xml -- only loaded when CE is absent
  Royalty/
    Defs/
      Royalty_Additions.xml  -- only loaded when Royalty is present
```

## Combat Extended Compatibility

CE makes sweeping changes to the combat system. Supporting both CE and vanilla requires careful design.

### CE Compatibility Pattern

```csharp
public static class CECompat
{
    public static readonly bool IsActive = ModsConfig.IsActive("CETeam.CombatExtended");

    // Use reflection to avoid compile-time dependency
    private static readonly Type ProjectilePropertiesCE =
        IsActive ? AccessTools.TypeByName("CombatExtended.ProjectilePropertiesCE") : null;

    public static float GetArmor(Pawn pawn, StatDef armorStat)
    {
        if (IsActive)
        {
            // CE replaces armor stats entirely
            return GetCEArmor(pawn);
        }
        return pawn.GetStatValue(armorStat);
    }

    private static float GetCEArmor(Pawn pawn)
    {
        // Use reflection to call CE methods
        var method = AccessTools.Method(
            AccessTools.TypeByName("CombatExtended.CE_Utility"),
            "GetArmorValue");
        return (float)method.Invoke(null, new object[] { pawn });
    }
}
```

### CE XML Patches

CE expects specific XML structures. Use `PatchOperationFindMod` to provide CE-compatible Defs:

```xml
<Patch>
    <Operation Class="PatchOperationFindMod">
        <mods><li>Combat Extended</li></mods>
        <match Class="PatchOperationReplace">
            <xpath>Defs/ThingDef[defName="MyGun"]/verbs</xpath>
            <value>
                <verbs>
                    <li Class="CombatExtended.VerbPropertiesCE">
                        <verbClass>CombatExtended.Verb_ShootCE</verbClass>
                        <!-- CE-specific verb properties -->
                    </li>
                </verbs>
            </value>
        </match>
    </Operation>
</Patch>
```

## Vanilla Expanded Framework Integration

VEF provides shared systems that many mods rely on. Making your mod VEF-aware:

```csharp
// Check if VEF is present
public static readonly bool VEFActive =
    ModsConfig.IsActive("OskarPotocki.VanillaExpandedFramework");

// Use VEF utilities when available
[StaticConstructorOnStartup]
public static class VEFCompat
{
    static VEFCompat()
    {
        if (VEFActive)
        {
            // Access VEF types via reflection
            var shieldType = AccessTools.TypeByName(
                "VFECore.Shields.ShieldManager");
            if (shieldType != null)
            {
                // Register with VEF shield system, etc.
            }
        }
    }
}
```

Making VEF a hard dependency (if appropriate) gives you direct type access without reflection:

```xml
<!-- In About.xml -->
<modDependencies>
    <li>
        <packageId>OskarPotocki.VanillaExpandedFramework</packageId>
        <displayName>Vanilla Expanded Framework</displayName>
    </li>
</modDependencies>
```

## Debugging Compatibility Issues

### List All Harmony Patches

```csharp
[DebugAction("MyMod", "List All Patches")]
public static void ListPatches()
{
    foreach (var method in Harmony.GetAllPatchedMethods())
    {
        var patches = Harmony.GetPatchInfo(method);
        if (patches == null) continue;

        Log.Message($"Patched: {method.DeclaringType?.Name}.{method.Name}");
        foreach (var prefix in patches.Prefixes)
            Log.Message($"  Prefix: {prefix.owner} (priority {prefix.priority})");
        foreach (var postfix in patches.Postfixes)
            Log.Message($"  Postfix: {postfix.owner} (priority {postfix.priority})");
        foreach (var transpiler in patches.Transpilers)
            Log.Message($"  Transpiler: {transpiler.owner}");
    }
}
```

### Detect Conflicting Patches

```csharp
public static void CheckForConflicts(string myHarmonyId)
{
    foreach (var method in Harmony.GetAllPatchedMethods())
    {
        var patches = Harmony.GetPatchInfo(method);
        bool myPatch = patches.Prefixes.Any(p => p.owner == myHarmonyId) ||
                        patches.Postfixes.Any(p => p.owner == myHarmonyId);

        if (!myPatch) continue;

        // Check if any other mod also patches this method with a prefix
        // that skips the original
        var conflicting = patches.Prefixes
            .Where(p => p.owner != myHarmonyId)
            .ToList();

        if (conflicting.Any())
        {
            Log.Warning($"[MyMod] Potential conflict on {method.Name}: " +
                $"also patched by {string.Join(", ", conflicting.Select(p => p.owner))}");
        }
    }
}
```

## Summary

1. **Use `ModsConfig.IsActive` with packageId** for reliable mod detection
2. **Cache detection results** -- mod list does not change during gameplay
3. **Use About.xml `loadAfter`** for soft dependencies
4. **Use PatchOperationFindMod** for conditional XML patches
5. **Use LoadFolders.xml with IfModActive** for whole-folder conditional loading
6. **Prefer Postfix over Prefix** to minimize Harmony conflicts
7. **Use HarmonyPriority and HarmonyBefore/After** for ordering control
8. **Use Prepare() for conditional patch classes**
9. **Use reflection for soft C# dependencies** -- avoid compile-time references
10. **Separate compat code into its own assembly** for clean architecture
