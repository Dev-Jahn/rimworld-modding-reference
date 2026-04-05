# Harmony Patching

Harmony 2.x is the standard runtime patching library used by nearly every RimWorld mod that needs to modify game behavior. It allows multiple mods to patch the same methods without conflict, preserving the original code while injecting custom logic.

## Setup and Initialization

### Creating a Harmony Instance

Every mod that uses Harmony needs a unique instance ID. Convention is `author.modname` matching your `packageId`.

```csharp
using HarmonyLib;
using Verse;

// Option 1: In Mod constructor (earliest possible)
public class MyMod : Mod
{
    public MyMod(ModContentPack content) : base(content)
    {
        var harmony = new Harmony("authorname.mymod");
        harmony.PatchAll(); // Scans assembly for [HarmonyPatch] classes
    }
}

// Option 2: In StaticConstructorOnStartup (after Defs are loaded)
[StaticConstructorOnStartup]
public static class HarmonyInit
{
    static HarmonyInit()
    {
        var harmony = new Harmony("authorname.mymod");
        harmony.PatchAll();
    }
}
```

### When to Patch

- **Mod constructor**: Patches are active before Defs load. Use when patching loading-phase methods.
- **StaticConstructorOnStartup**: Patches are applied after all Defs are loaded and DefOf fields are populated. Preferred for most gameplay patches.

### PatchAll vs Selective Patching

```csharp
// PatchAll() scans the calling assembly for all [HarmonyPatch] classes
harmony.PatchAll();

// PatchAll with explicit assembly
harmony.PatchAll(Assembly.GetExecutingAssembly());

// Patch a specific category only
harmony.PatchCategory("optional-features");

// Patch only uncategorized patches
harmony.PatchAllUncategorized();
```

---

## Attribute-Based Patching

The recommended approach. Decorate classes and methods with attributes; `PatchAll()` discovers and applies them automatically.

### Basic Syntax

```csharp
[HarmonyPatch(typeof(TargetClass), nameof(TargetClass.TargetMethod))]
public static class TargetClass_TargetMethod_Patch
{
    // Method named "Prefix" is auto-detected as a prefix patch
    static bool Prefix() { return true; }

    // Method named "Postfix" is auto-detected as a postfix patch
    static void Postfix() { }
}
```

### HarmonyPatch Attribute Overloads

```csharp
// Basic: class + method name
[HarmonyPatch(typeof(SomeClass), nameof(SomeClass.Method))]

// With parameter types (for overloaded methods)
[HarmonyPatch(typeof(SomeClass), nameof(SomeClass.Method),
    new Type[] { typeof(int), typeof(string) })]

// With argument variations (ref, out, pointer)
[HarmonyPatch(typeof(SomeClass), "Method",
    new Type[] { typeof(int), typeof(string) },
    new ArgumentType[] { ArgumentType.Normal, ArgumentType.Ref })]

// Property getter
[HarmonyPatch(typeof(SomeClass), nameof(SomeClass.MyProperty), MethodType.Getter)]

// Property setter
[HarmonyPatch(typeof(SomeClass), nameof(SomeClass.MyProperty), MethodType.Setter)]

// Constructor (default)
[HarmonyPatch(typeof(SomeClass), MethodType.Constructor)]

// Constructor (with parameters)
[HarmonyPatch(typeof(SomeClass), MethodType.Constructor,
    new Type[] { typeof(int) })]

// Static constructor
[HarmonyPatch(typeof(SomeClass), MethodType.StaticConstructor)]
```

### Splitting Attributes Across Class and Methods

```csharp
[HarmonyPatch(typeof(SomeClass))]
public static class SomeClassPatches
{
    [HarmonyPostfix]
    [HarmonyPatch(nameof(SomeClass.MethodA))]
    static void MethodA_Postfix() { }

    [HarmonyPrefix]
    [HarmonyPatch(nameof(SomeClass.MethodB))]
    static bool MethodB_Prefix() { return true; }
}
```

### Patch Categories

```csharp
[HarmonyPatch(typeof(SomeClass), nameof(SomeClass.Method))]
[HarmonyPatchCategory("optional-features")]
public static class OptionalPatch
{
    static void Postfix() { }
}

// Then selectively apply:
harmony.PatchCategory("optional-features");
```

---

## Manual Patching

For cases where attribute-based patching is insufficient (dynamic targets, runtime decisions).

```csharp
var harmony = new Harmony("authorname.mymod");

MethodInfo original = AccessTools.Method(typeof(SomeClass), "SomeMethod");
MethodInfo prefix = AccessTools.Method(typeof(MyPatches), nameof(MyPatches.MyPrefix));
MethodInfo postfix = AccessTools.Method(typeof(MyPatches), nameof(MyPatches.MyPostfix));

harmony.Patch(original,
    prefix: new HarmonyMethod(prefix),
    postfix: new HarmonyMethod(postfix));
```

### AccessTools Reference

`AccessTools` is a reflection utility that simplifies finding members:

```csharp
// Find methods
MethodInfo m = AccessTools.Method(typeof(Class), "MethodName");
MethodInfo m = AccessTools.Method(typeof(Class), "MethodName",
    new Type[] { typeof(int) }); // overload

// Find fields (including private)
FieldInfo f = AccessTools.Field(typeof(Class), "fieldName");

// Find properties
PropertyInfo p = AccessTools.Property(typeof(Class), "PropertyName");

// Find constructors
ConstructorInfo c = AccessTools.Constructor(typeof(Class));
ConstructorInfo c = AccessTools.Constructor(typeof(Class),
    new Type[] { typeof(int) }); // parameterized

// Find nested/inner types
Type inner = AccessTools.Inner(typeof(OuterClass), "InnerClassName");

// Find type by string name
Type t = AccessTools.TypeByName("Namespace.ClassName");

// Get all declared methods
List<MethodInfo> methods = AccessTools.GetDeclaredMethods(typeof(Class));

// Create field ref for fast access (avoids reflection overhead)
AccessTools.FieldRef<MyClass, int> fieldRef =
    AccessTools.FieldRefAccess<MyClass, int>("privateField");
```

---

## Prefix Patches

Prefixes execute **before** the original method. They can modify arguments, skip the original, or set up state for a paired postfix.

### Method Signature

All patch methods must be `static`. The method name can be `Prefix` (auto-detected) or any name with `[HarmonyPrefix]`.

```csharp
// Void prefix: always runs, never skips original
static void Prefix() { }

// Bool prefix: return false to skip the original method
static bool Prefix() { return true; }
```

### Special Injected Parameters

| Parameter | Description |
|---|---|
| `TargetType __instance` | The object instance (for instance methods). Type should be the target class or a base type. |
| `ref ReturnType __result` | The return value. Set this when skipping the original (returning `false`). |
| `ref StateType __state` | Shared state between prefix and postfix. Must be `out` in prefix, `ref` in postfix. Must be in the same patch class. |
| `ref ParamType paramName` | Original method parameters by name. Use `ref` to modify before the original runs. |
| `ref int ___privateFieldName` | Access private fields with three underscores. Name must match the field name. |
| `MethodBase __originalMethod` | The MethodBase of the method being patched. |

### Examples

```csharp
// Skip the original method and set a custom return value
[HarmonyPatch(typeof(Pawn), nameof(Pawn.CanReach))]
public static class Pawn_CanReach_Patch
{
    static bool Prefix(Pawn __instance, ref bool __result, LocalTargetInfo dest)
    {
        if (__instance.IsColonist && SomeCondition(dest))
        {
            __result = true;  // Set return value
            return false;     // Skip original
        }
        return true;          // Run original normally
    }
}

// Modify arguments before the original runs
[HarmonyPatch(typeof(DamageWorker), nameof(DamageWorker.Apply))]
public static class DamageWorker_Apply_Patch
{
    static void Prefix(ref DamageInfo dinfo)
    {
        dinfo.SetAmount(dinfo.Amount * 2f); // Double all damage
    }
}

// Share state with a postfix
[HarmonyPatch(typeof(SomeClass), nameof(SomeClass.SomeMethod))]
public static class TimingPatch
{
    static void Prefix(out Stopwatch __state)
    {
        __state = Stopwatch.StartNew();
    }

    static void Postfix(Stopwatch __state)
    {
        __state.Stop();
        Log.Message($"Method took {__state.ElapsedMilliseconds}ms");
    }
}
```

### Skip Behavior

When multiple prefixes target the same method:
- The first prefix returning `false` **skips all remaining prefixes** that have side effects (non-void return, ref arguments).
- Prefixes with no side effects (void return, no ref args) still execute even after a skip.
- The original method is skipped.
- All postfixes still execute.

**Best practice**: Avoid skipping unless absolutely necessary. Prefer postfixes for better compatibility with other mods.

---

## Postfix Patches

Postfixes execute **after** the original method. They are **guaranteed to run** regardless of what prefixes do or whether the original throws.

### Method Signature

```csharp
// Basic postfix
static void Postfix() { }

// Modify the return value
static void Postfix(ref ReturnType __result) { }
```

### Special Injected Parameters

Same as prefix parameters, plus:

| Parameter | Description |
|---|---|
| `ref ReturnType __result` | The return value from the original. Modify via `ref`. |
| `Exception __exception` | The exception thrown by the original (or null). Read-only. |
| `StateType __state` | State set by the prefix in the same patch class. |

### Examples

```csharp
// Read and modify the return value
[HarmonyPatch(typeof(StatWorker), nameof(StatWorker.GetValueUnfinalized))]
public static class StatWorker_GetValue_Patch
{
    static void Postfix(ref float __result, StatRequest req)
    {
        if (req.Thing is Pawn pawn && pawn.IsColonist)
        {
            __result *= 1.5f; // 50% bonus for colonists
        }
    }
}

// Access private fields (three underscores)
[HarmonyPatch(typeof(Building_Door), nameof(Building_Door.Tick))]
public static class Building_Door_Tick_Patch
{
    static void Postfix(Building_Door __instance, ref int ___ticksUntilClose)
    {
        // ___ticksUntilClose maps to private field "ticksUntilClose"
        if (__instance.FreePassage)
            ___ticksUntilClose = 0;
    }
}

// Pass-through postfix for IEnumerable results
[HarmonyPatch(typeof(ThingComp), nameof(ThingComp.CompGetGizmosExtra))]
public static class CompGetGizmosExtra_Patch
{
    static IEnumerable<Gizmo> Postfix(IEnumerable<Gizmo> __result)
    {
        // Yield all original gizmos
        foreach (var gizmo in __result)
            yield return gizmo;

        // Add new gizmos
        yield return new Command_Action
        {
            defaultLabel = "My Gizmo",
            action = () => Log.Message("Clicked!")
        };
    }
}
```

---

## Transpiler Patches

Transpilers modify the **IL (Intermediate Language) bytecode** of the original method. They execute once at patch time, not at runtime. Use transpilers when prefix/postfix cannot achieve the desired change (e.g., modifying logic in the middle of a method).

### Method Signature

```csharp
static IEnumerable<CodeInstruction> Transpiler(
    IEnumerable<CodeInstruction> instructions)

// With optional parameters
static IEnumerable<CodeInstruction> Transpiler(
    IEnumerable<CodeInstruction> instructions,
    ILGenerator generator,        // For creating labels, locals
    MethodBase original)          // Reference to the patched method
```

### Basic Pattern: Find and Modify

```csharp
using System.Reflection.Emit;

[HarmonyPatch(typeof(SomeClass), nameof(SomeClass.SomeMethod))]
public static class SomeMethod_Transpiler
{
    static IEnumerable<CodeInstruction> Transpiler(
        IEnumerable<CodeInstruction> instructions)
    {
        var codes = new List<CodeInstruction>(instructions);

        for (int i = 0; i < codes.Count; i++)
        {
            // Find a specific method call and replace it
            if (codes[i].opcode == OpCodes.Call &&
                codes[i].operand is MethodInfo method &&
                method.Name == "OldMethod")
            {
                codes[i].operand = AccessTools.Method(
                    typeof(MyPatches), nameof(MyPatches.NewMethod));
            }
        }

        return codes;
    }
}
```

### Yield-Based Pattern: Insert Before/After

```csharp
[HarmonyPatch(typeof(SomeClass), nameof(SomeClass.SomeMethod))]
public static class InsertTranspiler
{
    static readonly FieldInfo f_target = AccessTools.Field(
        typeof(SomeClass), "someField");

    static IEnumerable<CodeInstruction> Transpiler(
        IEnumerable<CodeInstruction> instructions)
    {
        foreach (var instruction in instructions)
        {
            // Insert a call BEFORE the field store
            if (instruction.StoresField(f_target))
            {
                yield return new CodeInstruction(OpCodes.Call,
                    AccessTools.Method(typeof(InsertTranspiler),
                        nameof(MyInterceptMethod)));
            }

            yield return instruction;
        }
    }

    static void MyInterceptMethod()
    {
        // Injected logic
    }
}
```

### CodeMatcher (Harmony 2.x)

`CodeMatcher` provides a fluent API for searching and manipulating IL:

```csharp
static IEnumerable<CodeInstruction> Transpiler(
    IEnumerable<CodeInstruction> instructions)
{
    return new CodeMatcher(instructions)
        .MatchForward(false,
            new CodeMatch(OpCodes.Ldarg_0),
            new CodeMatch(OpCodes.Ldfld, AccessTools.Field(
                typeof(SomeClass), "someField")),
            new CodeMatch(OpCodes.Call))
        .SetOperandAndAdvance(AccessTools.Method(
            typeof(MyPatches), nameof(MyPatches.Replacement)))
        .InstructionEnumeration();
}
```

### Common OpCodes

| OpCode | Description |
|---|---|
| `Ldarg_0` | Load `this` (instance methods) or first argument (static) |
| `Ldarg_1` through `Ldarg_3` | Load argument 1-3 |
| `Ldfld` | Load instance field |
| `Stfld` | Store instance field |
| `Ldsfld` | Load static field |
| `Call` | Call a method (non-virtual) |
| `Callvirt` | Call a virtual method |
| `Ret` | Return from method |
| `Br` / `Br_S` | Unconditional branch |
| `Brtrue` / `Brfalse` | Conditional branch |
| `Nop` | No operation (safe replacement for removed code) |
| `Ldc_I4` | Load integer constant |
| `Ldc_R4` | Load float constant |
| `Ldstr` | Load string constant |

### Transpiler Best Practices

1. **Use unique anchors**: Search for patterns that are unlikely to change or conflict.
2. **Minimize changes**: Modify as little IL as possible.
3. **Replace with Nop**: Instead of removing instructions, replace with `Nop` to preserve label targets.
4. **Watch the stack**: Every value pushed must be consumed. "You mess with the stack you mess with the devil."
5. **Use ILSpy or dnSpy**: Always examine the target method's IL before writing a transpiler.
6. **Test with other mods**: Transpilers can conflict if multiple mods modify the same method.

---

## Finalizer Patches

Finalizers wrap the entire patched method (including all prefix/postfix patches) in a try/catch. They guarantee execution even when exceptions are thrown.

### Method Signature

```csharp
// Observe exceptions (does not alter flow)
static void Finalizer(Exception __exception)
{
    if (__exception != null)
        Log.Error($"Caught: {__exception}");
}

// Suppress or remap exceptions
static Exception Finalizer(Exception __exception)
{
    if (__exception is NullReferenceException)
        return null; // Suppress
    return __exception; // Rethrow original
}

// Guaranteed cleanup
static Exception Finalizer(Exception __exception)
{
    SomeResource.Cleanup();
    return __exception;
}
```

### Use Cases in RimWorld

- Preventing a modded method from crashing the game loop
- Logging errors for debugging without disrupting gameplay
- Cleaning up state when a patched method fails

---

## Reverse Patches

Reverse patches copy the implementation of an original method into your stub, allowing you to call private methods without reflection.

```csharp
[HarmonyPatch]
public class MyPatches
{
    // This stub will contain a copy of the original method's code
    [HarmonyReversePatch]
    [HarmonyPatch(typeof(Pawn), "SomePrivateMethod")]
    public static int CallPrivateMethod(Pawn instance, int arg)
    {
        // Stub: replaced at runtime with the original's code
        throw new NotImplementedException("Harmony reverse patch stub");
    }
}

// Usage: call the private method directly
int result = MyPatches.CallPrivateMethod(somePawn, 42);
```

### Reverse Patch Types

| Type | Description |
|---|---|
| `HarmonyReversePatchType.Original` (default) | Copies the unmodified original method, ignoring all other patches. |
| `HarmonyReversePatchType.Snapshot` | Copies the method with all currently-applied transpilers. Future transpilers do not affect the snapshot. |

---

## Patch Priority and Ordering

When multiple mods patch the same method, execution order matters.

### HarmonyPriority

```csharp
[HarmonyPatch(typeof(SomeClass), nameof(SomeClass.Method))]
[HarmonyPriority(Priority.High)] // Run this patch before others
public static class HighPriorityPatch
{
    static void Postfix() { }
}
```

### Priority Constants

| Priority | Value | Description |
|---|---|---|
| `Priority.Last` | 0 | Run after all others |
| `Priority.VeryLow` | 100 | |
| `Priority.Low` | 200 | |
| `Priority.LowerThanNormal` | 300 | |
| `Priority.Normal` | 400 | Default |
| `Priority.HigherThanNormal` | 500 | |
| `Priority.High` | 600 | |
| `Priority.VeryHigh` | 700 | |
| `Priority.First` | 800 | Run before all others |

### Named Ordering

```csharp
[HarmonyPatch(typeof(SomeClass), nameof(SomeClass.Method))]
[HarmonyBefore("other.mod.id")]  // Run before the named mod's patches
[HarmonyAfter("another.mod.id")] // Run after the named mod's patches
public static class OrderedPatch
{
    static void Prefix() { }
}
```

---

## Auxiliary Methods

### Prepare (Conditional Patching)

```csharp
[HarmonyPatch(typeof(SomeClass), nameof(SomeClass.Method))]
public static class ConditionalPatch
{
    // Return false to skip this patch entirely
    static bool Prepare(MethodBase original)
    {
        // Only apply if another mod is loaded
        return ModsConfig.IsActive("othermod.packageid");
    }

    static void Postfix() { }
}
```

`Prepare` is called at least twice: once with `original = null` (initialization phase) and once for each target method. Inject `MethodBase original` to distinguish these calls.

### TargetMethod (Dynamic Targeting)

```csharp
[HarmonyPatch]
public static class DynamicTargetPatch
{
    static MethodBase TargetMethod()
    {
        // Find the method dynamically at patch time
        return AccessTools.Method(typeof(SomeClass), "SomeMethod");
    }

    static void Postfix() { }
}
```

### TargetMethods (Multiple Targets)

```csharp
[HarmonyPatch]
public static class MultiTargetPatch
{
    static IEnumerable<MethodBase> TargetMethods()
    {
        yield return AccessTools.Method(typeof(ClassA), "Method1");
        yield return AccessTools.Method(typeof(ClassB), "Method2");

        // Or dynamically discover methods
        foreach (var type in AccessTools.GetTypesFromAssembly(
            typeof(SomeBaseClass).Assembly))
        {
            var method = AccessTools.Method(type, "OverriddenMethod");
            if (method != null)
                yield return method;
        }
    }

    static void Prefix(MethodBase __originalMethod)
    {
        Log.Message($"Patched call to {__originalMethod.DeclaringType}.{__originalMethod.Name}");
    }
}
```

### Cleanup

```csharp
[HarmonyPatch(typeof(SomeClass), nameof(SomeClass.Method))]
public static class PatchWithCleanup
{
    static void Postfix() { }

    // Called after patching is complete
    static void Cleanup(MethodBase original, Exception __exception)
    {
        if (__exception != null)
            Log.Error($"Patch failed for {original}: {__exception}");
    }
}
```

---

## Patching Special Members

### Properties

```csharp
// Getter
[HarmonyPatch(typeof(Pawn), nameof(Pawn.IsColonist), MethodType.Getter)]
public static class Pawn_IsColonist_Patch
{
    static void Postfix(Pawn __instance, ref bool __result)
    {
        // Override the property return value
    }
}
```

### Constructors

```csharp
[HarmonyPatch(typeof(Thing), MethodType.Constructor)]
public static class Thing_Constructor_Patch
{
    static void Postfix(Thing __instance)
    {
        // Runs after every new Thing() call
    }
}

// Parameterized constructor
[HarmonyPatch(typeof(Thing), MethodType.Constructor,
    new Type[] { typeof(ThingDef) })]
public static class Thing_ParameterizedCtor_Patch
{
    static void Postfix(Thing __instance, ThingDef def)
    {
        Log.Message($"Created {def.defName}");
    }
}
```

### Generic Methods

Generic method patching is experimental and tricky. You must patch a specific closed generic type:

```csharp
// Patch DefDatabase<ThingDef>.GetNamed
[HarmonyPatch(typeof(DefDatabase<ThingDef>), nameof(DefDatabase<ThingDef>.GetNamed))]
public static class DefDatabase_GetNamed_Patch
{
    static void Postfix(string defName, ref ThingDef __result)
    {
        Log.Message($"Looked up ThingDef: {defName}");
    }
}
```

---

## Common RimWorld Patching Patterns

### Intercepting Tick Methods

```csharp
[HarmonyPatch(typeof(TickManager), nameof(TickManager.DoSingleTick))]
public static class TickManager_DoSingleTick_Patch
{
    static void Postfix()
    {
        // Runs every game tick
        MyModSystem.OnTick();
    }
}
```

### Adding Gizmos to Things

```csharp
[HarmonyPatch(typeof(Thing), nameof(Thing.GetGizmos))]
public static class Thing_GetGizmos_Patch
{
    static IEnumerable<Gizmo> Postfix(
        IEnumerable<Gizmo> __result, Thing __instance)
    {
        foreach (var g in __result) yield return g;

        if (__instance is Building_MyBuilding building)
        {
            yield return new Command_Action
            {
                defaultLabel = "Do Thing",
                icon = ContentFinder<Texture2D>.Get("UI/MyIcon"),
                action = () => building.DoCustomAction()
            };
        }
    }
}
```

### Modifying Float Menu Options

```csharp
[HarmonyPatch(typeof(FloatMenuMakerMap), "AddHumanlikeOrders")]
public static class AddHumanlikeOrders_Patch
{
    static void Postfix(Vector3 clickPos, Pawn pawn,
        List<FloatMenuOption> opts)
    {
        opts.Add(new FloatMenuOption("My Custom Action", () =>
        {
            // Handle click
        }));
    }
}
```

---

## Debugging Techniques

### Logging IL Instructions

```csharp
static IEnumerable<CodeInstruction> Transpiler(
    IEnumerable<CodeInstruction> instructions)
{
    var codes = instructions.ToList();
    for (int i = 0; i < codes.Count; i++)
    {
        Log.Message($"[{i}] {codes[i].opcode} {codes[i].operand}");
    }
    return codes;
}
```

### Harmony Debug Log

```csharp
// Enable Harmony's internal debug logging
Harmony.DEBUG = true;
// Logs are written to harmony.log.txt on the desktop
```

### Listing Applied Patches

```csharp
var patches = Harmony.GetAllPatchedMethods();
foreach (var method in patches)
{
    var info = Harmony.GetPatchInfo(method);
    Log.Message($"{method.DeclaringType}.{method.Name}:");
    foreach (var p in info.Prefixes)
        Log.Message($"  Prefix: {p.PatchMethod.DeclaringType}.{p.PatchMethod.Name} [{p.owner}]");
    foreach (var p in info.Postfixes)
        Log.Message($"  Postfix: {p.PatchMethod.DeclaringType}.{p.PatchMethod.Name} [{p.owner}]");
}
```

---

## Pitfalls

1. **Skipping original in prefix**: Breaks other mods that patch the same method. Prefer postfixes.
2. **Transpiler stack corruption**: Every push must have a corresponding pop. Use ILSpy to verify.
3. **Inlined methods**: Very short methods may be inlined by the JIT, making them unpatchable. Harmony attempts to prevent inlining but it is not guaranteed.
4. **Parameter name mismatch**: Injected parameters must match the original's parameter names exactly.
5. **ref vs non-ref `__result`**: Forgetting `ref` on `__result` means your modifications are discarded.
6. **Static fields in patch classes**: Patch classes can be static, but be aware of thread safety if patching methods called from multiple threads.
7. **Patching generic methods**: Experimental. Only specific closed instantiations can be patched, and behavior may vary.
8. **AccessTools.Constructor pitfall**: Can return `Object..ctor()` if it fails to find the declared constructor. Always verify the returned `ConstructorInfo` matches expectations.
