# Job System

The Job system is the core mechanism through which pawns perform actions in RimWorld. Every action a pawn takes -- walking, eating, sleeping, hauling, crafting, fighting -- is represented as a Job. Understanding the job system is essential for creating custom pawn behaviors.

## Core Architecture

```
ThinkTree (decision layer)
  └─ ThinkNode hierarchy
       └─ JobGiver / WorkGiver (selection layer)
            └─ Job (data container)
                 └─ JobDriver (execution layer)
                      └─ Toil sequence (atomic steps)
```

## JobDef

A `JobDef` is the XML blueprint that declares a job type. It specifies which `JobDriver` class implements the behavior and basic metadata.

### XML Structure

```xml
<JobDef>
  <defName>MyCustomJob</defName>
  <driverClass>MyMod.JobDriver_MyCustomJob</driverClass>
  <reportString>doing something to TargetA.</reportString>
  <casualInterruptible>true</casualInterruptible>
  <allowOpportunisticPrefix>false</allowOpportunisticPrefix>
  <suspendable>true</suspendable>
  <taleOnCompletion>DidMyThing</taleOnCompletion>
  <neverFleeFromEnemies>false</neverFleeFromEnemies>
</JobDef>
```

### Key JobDef Fields

| Field | Type | Description |
|-------|------|-------------|
| `defName` | string | Unique identifier |
| `driverClass` | Type | The C# JobDriver class |
| `reportString` | string | Text shown in pawn's current-action tooltip. Use `TargetA`, `TargetB`, `TargetC` as placeholders. |
| `casualInterruptible` | bool | Whether the job can be interrupted by casual actions (default `true`) |
| `allowOpportunisticPrefix` | bool | Whether the pawn can do opportunistic hauling before this job |
| `suspendable` | bool | Whether the job can be suspended and resumed |
| `taleOnCompletion` | TaleDef | Story event recorded upon completion |
| `neverFleeFromEnemies` | bool | If true, pawn will not flee even if enemies appear |
| `playerInterruptible` | bool | Whether the player can cancel this job |
| `collideWithPawns` | bool | Whether the pawn collides with others during the job |
| `isIdle` | bool | Whether this counts as an idle job |

## Job Class

The `Job` class is a data container holding the specific parameters for a single job instance. It holds the `JobDef` plus target references and configuration values.

```csharp
// Creating a Job instance
Job job = JobMaker.MakeJob(MyJobDefOf.MyCustomJob, targetThing);
job.count = 5;
job.expiryInterval = 2000; // ticks before job expires
job.checkOverrideOnExpire = true;

// Assigning the job to a pawn
pawn.jobs.TryTakeOrderedJob(job);
// Or within a JobGiver:
return job;
```

### Target Indices

A Job can reference up to three targets via `TargetIndex` enum values:

| Index | Property | Purpose |
|-------|----------|---------|
| `TargetIndex.A` | `job.targetA` | Primary target (thing, cell, or pawn) |
| `TargetIndex.B` | `job.targetB` | Secondary target (e.g., destination cell) |
| `TargetIndex.C` | `job.targetC` | Tertiary target |

Each target is a `LocalTargetInfo` which can hold either a `Thing` or an `IntVec3` cell position.

Jobs can also use queued targets via `job.targetQueueA` / `job.targetQueueB` for multi-target operations (e.g., hauling multiple items).

## JobDriver

The `JobDriver` is the C# class responsible for the actual execution of a job. It breaks the work into sequential steps called **Toils**.

### Abstract Methods

Every JobDriver subclass must implement:

```csharp
public class JobDriver_MyCustomJob : JobDriver
{
    // Reserve required targets before job begins
    public override bool TryMakePreToilReservations(bool errorOnFailed)
    {
        return pawn.Reserve(job.targetA, job, 1, -1, null, errorOnFailed);
    }

    // Define the sequence of toils
    protected override IEnumerable<Toil> MakeNewToils()
    {
        // Fail conditions applied to all toils
        this.FailOnDespawnedNullOrForbidden(TargetIndex.A);
        this.FailOnBurningImmobile(TargetIndex.A);

        // Toil 1: Walk to target
        yield return Toils_Goto.GotoThing(TargetIndex.A, PathEndMode.Touch);

        // Toil 2: Perform work
        Toil workToil = ToilMaker.MakeToil("MakeNewToils");
        workToil.defaultCompleteMode = ToilCompleteMode.Delay;
        workToil.defaultDuration = 300; // 5 seconds at 60 tps
        workToil.WithProgressBarToilDelay(TargetIndex.A);
        workToil.initAction = () =>
        {
            // Called once when toil begins
            Log.Message("Starting work on " + TargetThingA);
        };
        workToil.tickAction = () =>
        {
            // Called every tick while toil is active
            pawn.skills.Learn(SkillDefOf.Crafting, 0.1f);
        };
        workToil.AddFinishAction(() =>
        {
            // Called when toil completes or is interrupted
            Log.Message("Finished or interrupted");
        });
        yield return workToil;

        // Toil 3: Final action
        yield return new Toil
        {
            initAction = () =>
            {
                Thing target = job.targetA.Thing;
                // Do something with the target
            },
            defaultCompleteMode = ToilCompleteMode.Instant
        };
    }
}
```

### JobDriver Lifecycle

```
1. TryMakePreToilReservations() → reserve targets
2. SetupToils()  [internal]   → calls MakeNewToils(), builds toil list
3. For each Toil:
   a. preInitActions  → run once before init
   b. initAction      → run once when toil starts
   c. Loop each tick:
      i.   preTickActions
      ii.  tickAction
      iii. endConditions checked
   d. When complete mode satisfied:
      i.  finishActions  → run on completion
      ii. Advance to next toil
4. When all toils complete → job ends successfully
5. If fail condition triggers → CleanupToils → job ends with failure
```

### Key JobDriver Properties

```csharp
// Access the pawn performing the job
Pawn pawn = this.pawn;

// Access targets
Thing targetA = this.TargetThingA;
IntVec3 cellB = this.TargetLocB;
LocalTargetInfo targetInfo = job.GetTarget(TargetIndex.A);

// Job state
bool onLastToil = this.OnLastToil;
int curToilIndex = this.CurToilIndex;
Map map = this.Map;
```

## Toil System

A `Toil` is the smallest unit of work within a job. Each toil represents one atomic step.

### Toil Fields

| Field | Type | Description |
|-------|------|-------------|
| `initAction` | `Action` | Runs once when the toil begins |
| `tickAction` | `Action` | Runs every tick while active |
| `finishActions` | `List<Action>` | Run when the toil ends (success or failure) |
| `preInitActions` | `List<Action>` | Run before initAction |
| `preTickActions` | `List<Action>` | Run before each tickAction |
| `endConditions` | `List<Func<JobCondition>>` | Checked each tick for early termination |
| `defaultCompleteMode` | `ToilCompleteMode` | How the toil decides it is done |
| `defaultDuration` | `int` | Duration in ticks (for `Delay` mode) |
| `handlingFacing` | `bool` | Whether toil manages pawn facing direction |
| `socialMode` | `RandomSocialMode` | Controls random social interactions during toil |
| `activeSkill` | `Func<SkillDef>` | Skill shown as being used |
| `atomicWithPrevious` | `bool` | Toil groups with previous toil as an atomic unit |

### ToilCompleteMode

| Mode | Behavior |
|------|----------|
| `Instant` | Completes immediately after initAction runs |
| `Delay` | Runs for `defaultDuration` ticks, then completes |
| `FinishedBusy` | Completes when pawn's `stances.FullBodyBusy` becomes false |
| `PatherArrival` | Completes when the pawn arrives at its path destination |
| `Never` | Never completes on its own; must be ended by code calling `ReadyForNextToil()` |

### Built-in Toil Helpers

RimWorld provides static helper classes for common toil patterns:

```csharp
// Navigation
Toils_Goto.GotoThing(TargetIndex.A, PathEndMode.Touch);
Toils_Goto.GotoCell(TargetIndex.B, PathEndMode.OnCell);
Toils_Goto.GotoCell(TargetIndex.B, PathEndMode.ClosestTouch);

// Hauling
Toils_Haul.StartCarryThing(TargetIndex.A);
Toils_Haul.CarryHauledThingToCell(TargetIndex.B);
Toils_Haul.PlaceHauledThingInCell(TargetIndex.B, nextToil, storageMode: true);
Toils_Haul.CarryHauledThingToContainer();

// Reservation
Toils_Reserve.Reserve(TargetIndex.A, 1);
Toils_Reserve.Release(TargetIndex.A);

// Recipes / Bills
Toils_Recipe.MakeUnfinishedThingIfNeeded();
Toils_Recipe.DoRecipeWork();
Toils_Recipe.FinishRecipeAndStartStoringProduct();

// General
Toils_General.Wait(duration);
Toils_General.WaitWith(TargetIndex.A, duration, useProgressBar: true);
Toils_General.DoAtomic(delegate { /* ... */ });
Toils_General.Label("myLabel");
Toils_General.JumpIf(() => condition, targetToil);

// Ingest (eating/drinking)
Toils_Ingest.TakeMealFromDispenser(TargetIndex.A, pawn);
Toils_Ingest.ChewIngestible(pawn, toChewDuration, TargetIndex.A);
Toils_Ingest.FinalizeIngest(pawn, TargetIndex.A);
```

### Fail Conditions and Extensions

Fail conditions can be chained onto individual toils or applied globally to the JobDriver:

```csharp
// Global fail conditions (apply to all toils)
this.FailOnDespawnedNullOrForbidden(TargetIndex.A);
this.FailOnBurningImmobile(TargetIndex.A);
this.FailOnThingMissingDesignation(TargetIndex.A, DesignationDefOf.Deconstruct);
this.FailOnCannotTouch(TargetIndex.A, PathEndMode.Touch);
this.FailOnDestroyedOrNull(TargetIndex.A);
this.FailOn(() => customFailCondition);
this.FailOnForbidden(TargetIndex.A);
this.FailOnSomeonePhysicallyInteracting(TargetIndex.A);
this.FailOnDowned(TargetIndex.A);

// Per-toil conditions
toil.FailOn(() => someCondition);
toil.EndOnDespawnedOrNull(TargetIndex.A, JobCondition.Incompletable);
toil.AddEndCondition(() => someCheck ? JobCondition.Ongoing : JobCondition.Succeeded);
```

### JobCondition Values

| Value | Meaning |
|-------|---------|
| `Ongoing` | Job should continue |
| `Succeeded` | Job completed successfully |
| `Incompletable` | Job cannot be completed (interrupted) |
| `Errored` | Job encountered an error |

## Reservation System

The reservation system prevents multiple pawns from working on the same target simultaneously.

### ReservationManager

```csharp
// Reserve a target for this pawn's job
bool success = pawn.Reserve(target, job, maxPawns: 1, stackCount: -1,
                            layer: null, errorOnFailed: true);

// Check if target is reserved
bool isReserved = pawn.Map.reservationManager.IsReservedByAnyoneOf(target, faction);

// Check who reserved a target
Pawn reserver = pawn.Map.reservationManager.FirstRespectedReserver(target, pawn);

// Can this pawn reserve a target?
bool canReserve = pawn.CanReserve(target, maxPawns: 1, stackCount: -1);
bool canReserveAndReach = pawn.CanReserveAndReach(target, pathEndMode, danger);

// Release reservation (usually done automatically)
pawn.Map.reservationManager.Release(target, pawn, job);

// Release all reservations for a pawn
pawn.Map.reservationManager.ReleaseAllForTarget(target);
```

### Reservation in TryMakePreToilReservations

The method must return `true` if all required reservations succeed, or `false` if any fail:

```csharp
public override bool TryMakePreToilReservations(bool errorOnFailed)
{
    // Reserve primary target
    if (!pawn.Reserve(job.targetA, job, 1, -1, null, errorOnFailed))
        return false;

    // Reserve secondary target (e.g., a destination cell)
    if (!pawn.Reserve(job.targetB, job, 1, -1, null, errorOnFailed))
        return false;

    return true;
}
```

## PathEndMode

Controls how close the pawn needs to get to its target.

| Mode | Description |
|------|-------------|
| `None` | No pathfinding target |
| `OnCell` | Must stand exactly on the target cell |
| `Touch` | Must be adjacent to or on the target |
| `ClosestTouch` | Pathfind to the closest reachable adjacent cell |
| `InteractionCell` | Stand on the thing's designated interaction cell |

## JobGiver

A `JobGiver` is a `ThinkNode` subclass that determines whether a pawn should be given a specific job. It lives inside the ThinkTree and is evaluated during the pawn's decision-making process.

```csharp
public class JobGiver_DoMyThing : ThinkNode_JobGiver
{
    // The core method: return a Job or null
    protected override Job TryGiveJob(Pawn pawn)
    {
        // Check preconditions
        if (!pawn.health.capacities.CapableOf(PawnCapacityDefOf.Manipulation))
            return null;

        // Find a target
        Thing target = GenClosest.ClosestThingReachable(
            pawn.Position,
            pawn.Map,
            ThingRequest.ForDef(MyThingDefOf.TargetThing),
            PathEndMode.Touch,
            TraverseParms.For(pawn),
            maxDistance: 100f,
            validator: (Thing t) => !t.IsForbidden(pawn) && pawn.CanReserve(t)
        );

        if (target == null)
            return null;

        // Create and return the job
        return JobMaker.MakeJob(MyJobDefOf.MyCustomJob, target);
    }
}
```

## WorkGiver and WorkType

For work-related jobs (crafting, construction, hauling, etc.), RimWorld uses `WorkGiver` classes under the Work tab system.

### WorkTypeDef

Defines a category of work visible in the Work tab.

```xml
<WorkTypeDef>
  <defName>MyWorkType</defName>
  <labelShort>MyWork</labelShort>
  <pawnLabel>my worker</pawnLabel>
  <gerundLabel>doing my work</gerundLabel>
  <description>Performs custom work tasks.</description>
  <verb>work on custom stuff</verb>
  <naturalPriority>500</naturalPriority>
  <workTags>
    <li>ManualSkilled</li>
  </workTags>
  <relevantSkills>
    <li>Crafting</li>
  </relevantSkills>
</WorkTypeDef>
```

### WorkGiverDef

Links a WorkGiver C# class to a WorkType and a JobDef.

```xml
<WorkGiverDef>
  <defName>MyWorkGiver</defName>
  <giverClass>MyMod.WorkGiver_MyTask</giverClass>
  <workType>MyWorkType</workType>
  <verb>work on my thing</verb>
  <gerund>working on my thing</gerund>
  <priorityInType>100</priorityInType>
  <requiredCapacities>
    <li>Manipulation</li>
  </requiredCapacities>
</WorkGiverDef>
```

### WorkGiver_Scanner

The most common WorkGiver base class. It scans for potential work targets.

```csharp
public class WorkGiver_MyTask : WorkGiver_Scanner
{
    // What kind of things to scan for
    public override ThingRequest PotentialWorkThingRequest
    {
        get { return ThingRequest.ForDef(MyThingDefOf.TargetThing); }
    }

    // Filter the potential targets further
    public override bool HasJobOnThing(Pawn pawn, Thing t, bool forced = false)
    {
        if (t.IsForbidden(pawn))
            return false;
        if (!pawn.CanReserve(t, 1, -1, null, forced))
            return false;
        return true;
    }

    // Create the actual job for a valid target
    public override Job JobOnThing(Pawn pawn, Thing t, bool forced = false)
    {
        return JobMaker.MakeJob(MyJobDefOf.MyCustomJob, t);
    }

    // Optional: override for cell-based work
    public override bool HasJobOnCell(Pawn pawn, IntVec3 c, bool forced = false)
    {
        return false;
    }

    public override Job JobOnCell(Pawn pawn, IntVec3 c, bool forced = false)
    {
        return null;
    }
}
```

### PotentialWorkThingsGlobal

For work that applies to scattered targets across the map:

```csharp
public override IEnumerable<Thing> PotentialWorkThingsGlobal(Pawn pawn)
{
    return pawn.Map.listerThings.ThingsOfDef(MyThingDefOf.TargetThing);
}
```

## Job Priority and Interruption

### Priority Order

1. **ConstantThinkTree** -- checked every 30 ticks, interrupts all (flee, drafted actions)
2. **Mental state jobs** -- berserk, wander sad, etc.
3. **Lord duties** -- group activities (parties, caravans, raids)
4. **Player-ordered jobs** -- right-click forced actions
5. **Work jobs** -- based on Work tab priority settings (1 = highest, 4 = lowest)
6. **Idle jobs** -- wander, wait when nothing else to do

### Interruption Mechanics

A higher-priority job can interrupt a lower-priority one. When interrupted:

1. The current toil's `finishActions` are called
2. The driver's `CleanupToils()` runs
3. Reservations from the old job are released
4. The new job begins its reservation and toil sequence

```csharp
// Force-interrupt current job
pawn.jobs.EndCurrentJob(JobCondition.InterruptForced);

// Start a new job, potentially interrupting current
pawn.jobs.StartJob(newJob, JobCondition.InterruptOptional);

// Queue a job to run after current completes
pawn.jobs.jobQueue.EnqueueFirst(newJob);
```

## Complete Custom Job Example

### XML Definitions

```xml
<!-- Defs/JobDefs/Jobs_Custom.xml -->
<Defs>
  <JobDef>
    <defName>MeditateAtSpot</defName>
    <driverClass>MyMod.JobDriver_MeditateAtSpot</driverClass>
    <reportString>meditating at TargetA.</reportString>
    <casualInterruptible>true</casualInterruptible>
    <taleOnCompletion>Meditated</taleOnCompletion>
  </JobDef>

  <WorkGiverDef>
    <defName>MeditateAtSpotGiver</defName>
    <giverClass>MyMod.WorkGiver_MeditateAtSpot</giverClass>
    <workType>Research</workType>
    <verb>meditate</verb>
    <gerund>meditating</gerund>
    <priorityInType>50</priorityInType>
  </WorkGiverDef>
</Defs>
```

### C# Implementation

```csharp
// DefOf reference class
[DefOf]
public static class MyJobDefOf
{
    public static JobDef MeditateAtSpot;
}

// WorkGiver: decides when a pawn should meditate
public class WorkGiver_MeditateAtSpot : WorkGiver_Scanner
{
    public override ThingRequest PotentialWorkThingRequest =>
        ThingRequest.ForDef(ThingDefOf.MeditationSpot);

    public override bool HasJobOnThing(Pawn pawn, Thing t, bool forced = false)
    {
        if (t.IsForbidden(pawn) || !pawn.CanReserve(t, 1, -1, null, forced))
            return false;
        if (pawn.needs.mood != null && pawn.needs.mood.CurLevelPercentage > 0.9f)
            return false; // Only meditate when mood is not excellent
        return true;
    }

    public override Job JobOnThing(Pawn pawn, Thing t, bool forced = false)
    {
        return JobMaker.MakeJob(MyJobDefOf.MeditateAtSpot, t);
    }
}

// JobDriver: how the pawn actually meditates
public class JobDriver_MeditateAtSpot : JobDriver
{
    private const int MeditationDuration = 2500; // ~42 seconds
    private float meditationProgress;

    public override bool TryMakePreToilReservations(bool errorOnFailed)
    {
        return pawn.Reserve(job.targetA, job, 1, -1, null, errorOnFailed);
    }

    protected override IEnumerable<Toil> MakeNewToils()
    {
        this.FailOnDespawnedNullOrForbidden(TargetIndex.A);

        // Walk to meditation spot
        yield return Toils_Goto.GotoThing(TargetIndex.A, PathEndMode.InteractionCell);

        // Meditate
        Toil meditate = ToilMaker.MakeToil("MakeNewToils");
        meditate.defaultCompleteMode = ToilCompleteMode.Delay;
        meditate.defaultDuration = MeditationDuration;
        meditate.WithProgressBarToilDelay(TargetIndex.A);
        meditate.tickAction = () =>
        {
            pawn.skills?.Learn(SkillDefOf.Intellectual, 0.05f);
            pawn.GainComfortFromCellIfPossible();
            meditationProgress += 1f / MeditationDuration;
        };
        meditate.AddFinishAction(() =>
        {
            if (meditationProgress >= 0.95f)
            {
                pawn.needs?.mood?.thoughts?.memories
                    .TryGainMemory(ThoughtDefOf.AteWithoutTable); // placeholder
            }
        });
        meditate.handlingFacing = true;
        meditate.initAction = () =>
        {
            pawn.rotationTracker.FaceTarget(TargetThingA);
        };
        yield return meditate;
    }

    public override void ExposeData()
    {
        base.ExposeData();
        Scribe_Values.Look(ref meditationProgress, "meditationProgress", 0f);
    }
}
```

## PathFinding Integration

Jobs interact with RimWorld's pathfinding through `TraverseParms` and the pawn's `pather`.

```csharp
// Check if pawn can reach a target
bool canReach = pawn.CanReach(target, PathEndMode.Touch, Danger.Some);

// TraverseParms for pathfinding queries
TraverseParms tp = TraverseParms.For(pawn, Danger.Deadly, TraverseMode.ByPawn);

// Find closest reachable thing
Thing closest = GenClosest.ClosestThingReachable(
    pawn.Position, pawn.Map,
    ThingRequest.ForGroup(ThingRequestGroup.HaulableAlways),
    PathEndMode.Touch,
    TraverseParms.For(pawn),
    maxDistance: 9999f,
    validator: t => !t.IsForbidden(pawn) && pawn.CanReserve(t)
);

// During a job, the pawn's pather handles movement
// Toils_Goto sets up pathing automatically
// You can also manually start pathing:
pawn.pather.StartPath(destination, PathEndMode.Touch);
```

### Danger Levels

| Level | Description |
|-------|-------------|
| `Danger.None` | No danger areas |
| `Danger.Some` | Avoid some danger (default for most jobs) |
| `Danger.Deadly` | Will path through dangerous areas |
| `Danger.Unspecified` | System default |

## Common Patterns

### Hauling Pattern

```csharp
protected override IEnumerable<Toil> MakeNewToils()
{
    this.FailOnDestroyedOrNull(TargetIndex.A);
    yield return Toils_Goto.GotoThing(TargetIndex.A, PathEndMode.ClosestTouch);
    yield return Toils_Haul.StartCarryThing(TargetIndex.A);
    yield return Toils_Haul.CarryHauledThingToCell(TargetIndex.B);
    yield return Toils_Haul.PlaceHauledThingInCell(TargetIndex.B, null, true);
}
```

### Timed Work Pattern (e.g., Sowing)

```csharp
protected override IEnumerable<Toil> MakeNewToils()
{
    yield return Toils_Goto.GotoCell(TargetIndex.A, PathEndMode.Touch)
        .FailOn(() => !PlantUtility.GrowthSeasonNow(TargetLocA, Map));

    Toil sowToil = ToilMaker.MakeToil("MakeNewToils");
    sowToil.defaultCompleteMode = ToilCompleteMode.Never;
    sowToil.tickAction = () =>
    {
        workDone += pawn.GetStatValue(StatDefOf.PlantWorkSpeed);
        if (workDone >= WorkRequired)
        {
            // Spawn the plant
            Plant plant = (Plant)GenSpawn.Spawn(job.plantDefToSow, TargetLocA, Map);
            plant.Growth = 0.05f;
            pawn.skills?.Learn(SkillDefOf.Plants, 70f);
            ReadyForNextToil();
        }
    };
    sowToil.WithProgressBar(TargetIndex.A, () => workDone / WorkRequired);
    yield return sowToil;
}
```

### Combat / Ranged Attack Pattern (from Hunt)

```csharp
protected override IEnumerable<Toil> MakeNewToils()
{
    this.FailOn(delegate { return !job.ignoreDesignations
        && Map.designationManager.DesignationOn(Victim, DesignationDefOf.Hunt) == null; });

    // Move toward prey
    yield return Toils_Combat.TrySetJobToUseAttackVerb(TargetIndex.A);

    Toil approach = Toils_Combat.GotoCastPosition(TargetIndex.A, closeIfDowned: true);
    yield return approach;

    // Shoot / attack the target
    yield return Toils_Combat.CastVerb(TargetIndex.A);

    // Loop back to approach if target is still alive
    yield return Toils_Jump.JumpIfTargetNotDespawnedOrNull(TargetIndex.A, approach);
}
```
