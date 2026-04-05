# AI and Behavior

RimWorld's AI system drives all pawn decision-making through a layered architecture of ThinkTrees, mental states, the Lord system, and duties. Understanding these systems is crucial for creating mods that alter or extend pawn behavior.

## ThinkTree Structure

Every pawn's behavior is governed by one or more **ThinkTrees** -- hierarchical structures of `ThinkNode` objects that evaluate conditions and select jobs.

### Dual ThinkTree System

Each pawn possesses two think trees, evaluated in order:

| Tree | Check Frequency | Purpose |
|------|----------------|---------|
| **ConstantThinkTree** | Every 30 ticks | Urgent autonomous responses (flee explosions, hostility response). Overrides current jobs. Disabled when drafted. |
| **MainThinkTree** | When pawn needs new job | Standard behavior selection (work, eat, sleep, idle). |

The ConstantThinkTree is evaluated first. If it returns a valid job, the pawn's current job is interrupted and replaced.

### ThinkTreeDef

```xml
<ThinkTreeDef>
  <defName>MyCustomThinkTree</defName>
  <thinkRoot Class="ThinkNode_Priority">
    <subNodes>
      <li Class="MyMod.JobGiver_DoSomethingUrgent" />
      <li Class="ThinkNode_Subtree">
        <treeDef>Humanlike_PostMain</treeDef>
      </li>
    </subNodes>
  </thinkRoot>
  <!-- Inject into existing tree at this tag -->
  <insertTag>Humanlike_PostMain</insertTag>
  <insertPriority>100</insertPriority>
</ThinkTreeDef>
```

### Key ThinkTreeDef Fields

| Field | Type | Description |
|-------|------|-------------|
| `defName` | string | Unique identifier |
| `thinkRoot` | ThinkNode | The root node of the tree |
| `insertTag` | string | Tag for injecting this tree into another tree's hierarchy |
| `insertPriority` | int | Priority when multiple trees share the same insertion tag |

## ThinkNode Hierarchy

ThinkNodes form a tree where each node can have children (subNodes). The base `ThinkNode` class is abstract; you use concrete subclasses.

### Flow Control Nodes

| Node | Behavior |
|------|----------|
| `ThinkNode_Priority` | Evaluates children in order, returns first valid result |
| `ThinkNode_PrioritySorter` | Sorts children by their `GetPriority()` return value, evaluates highest first |
| `ThinkNode_Random` | Selects a random child |
| `ThinkNode_Subtree` | References another ThinkTreeDef as a sub-tree |
| `ThinkNode_ConditionalColonist` | Only evaluates children if pawn is a colonist |
| `ThinkNode_ConditionalNeedPercentageAbove` | Only if a need is above a threshold |
| `ThinkNode_ConditionalMentalState` | Only if pawn is in a specific mental state |
| `ThinkNode_ConditionalCanDoConstantThinkTreeJobNow` | Gate for constant think tree |

### JobGiver Nodes

`ThinkNode_JobGiver` is the base class for nodes that actually produce jobs:

```csharp
public class JobGiver_MyCustomAction : ThinkNode_JobGiver
{
    // Optional: priority for PrioritySorter nodes
    public override float GetPriority(Pawn pawn)
    {
        return 5.5f; // Higher = more likely to be chosen
    }

    protected override Job TryGiveJob(Pawn pawn)
    {
        // Return a Job if conditions are met, otherwise null
        if (!ShouldDoThis(pawn))
            return null;

        Thing target = FindTarget(pawn);
        if (target == null)
            return null;

        return JobMaker.MakeJob(MyJobDefOf.DoThing, target);
    }
}
```

### Existing Vanilla ThinkTree Insertion Tags

When creating custom ThinkTreeDefs, you can inject into these common tags:

| Tag | Location | Typical Use |
|-----|----------|-------------|
| `Humanlike_PostMain` | After main duties in humanlike tree | Custom high-priority actions |
| `Humanlike_PostDuty` | After duty evaluation | Supplement duty behavior |
| `Humanlike_PreMain` | Before main decision-making | Emergency or preprocessing |

### Custom ThinkNode Example

```csharp
// A conditional node that checks a custom condition
public class ThinkNode_ConditionalHasMyHediff : ThinkNode_Conditional
{
    public HediffDef hediff;

    protected override bool Satisfied(Pawn pawn)
    {
        return pawn.health.hediffSet.HasHediff(hediff);
    }
}
```

```xml
<!-- Usage in ThinkTreeDef -->
<ThinkTreeDef>
  <defName>MyConditionalTree</defName>
  <thinkRoot Class="ThinkNode_Priority">
    <subNodes>
      <li Class="MyMod.ThinkNode_ConditionalHasMyHediff">
        <hediff>MyCustomHediff</hediff>
        <subNodes>
          <li Class="MyMod.JobGiver_DoSpecialThing" />
        </subNodes>
      </li>
    </subNodes>
  </thinkRoot>
  <insertTag>Humanlike_PostMain</insertTag>
  <insertPriority>50</insertPriority>
</ThinkTreeDef>
```

## Mental States

Mental states represent extreme psychological conditions that override normal behavior. When a pawn enters a mental state, it ignores its regular ThinkTree and follows the mental state's dedicated behavior.

### MentalStateDef

```xml
<MentalStateDef>
  <defName>MyCustomMentalState</defName>
  <label>custom frenzy</label>
  <stateClass>MyMod.MentalState_CustomFrenzy</stateClass>
  <workerClass>MyMod.MentalStateWorker_CustomFrenzy</workerClass>
  <category>Aggro</category>
  <beginLetterLabel>custom frenzy</beginLetterLabel>
  <beginLetter>{PAWN_nameShort} has entered a custom frenzy!</beginLetter>
  <beginLetterDef>ThreatSmall</beginLetterDef>
  <recoveryMtbDays>1.0</recoveryMtbDays>
  <minTicksBeforeRecovery>2000</minTicksBeforeRecovery>
  <maxTicksBeforeRecovery>10000</maxTicksBeforeRecovery>
  <blockNormalSkills>true</blockNormalSkills>
</MentalStateDef>
```

### Key MentalStateDef Fields

| Field | Type | Description |
|-------|------|-------------|
| `stateClass` | Type | The MentalState C# class |
| `workerClass` | Type | MentalStateWorker that controls entry conditions |
| `category` | `MentalStateCategory` | Aggro, Malicious, NonAggro, etc. |
| `recoveryMtbDays` | float | Mean time between recovery attempts (in days) |
| `minTicksBeforeRecovery` | int | Minimum duration before recovery possible |
| `maxTicksBeforeRecovery` | int | Maximum duration (forced recovery) |
| `blockNormalSkills` | bool | Whether work skills are disabled |
| `allowBeatfire` | bool | Whether pawn will extinguish fires |

### MentalState Class

```csharp
public class MentalState_CustomFrenzy : MentalState
{
    public override void PreStart()
    {
        base.PreStart();
        // Setup when mental state begins
    }

    public override void MentalStateTick()
    {
        base.MentalStateTick();
        // Called every tick during the mental state
    }

    public override void PostEnd()
    {
        base.PostEnd();
        // Cleanup when mental state ends
    }

    public override RandomSocialMode SocialModeMax()
    {
        return RandomSocialMode.Off; // No social interactions
    }
}
```

### MentalStateWorker

Controls when a mental state can start:

```csharp
public class MentalStateWorker_CustomFrenzy : MentalStateWorker
{
    public override bool StateCanOccur(Pawn pawn)
    {
        // Check prerequisites for this mental state
        if (!base.StateCanOccur(pawn))
            return false;
        if (pawn.Downed || pawn.IsPrisoner)
            return false;
        return pawn.health.hediffSet.HasHediff(HediffDefOf.SomeCondition);
    }
}
```

## Mental Breaks

Mental breaks are triggered when a pawn's mood falls below certain thresholds. The `MentalBreaker` class manages this system.

### Thresholds

| Level | Threshold Calculation | MTB (Days) | Tick Check Interval |
|-------|----------------------|------------|---------------------|
| **Extreme** | `MentalBreakThreshold` stat base value | 0.6 | 150 ticks |
| **Major** | Base + 0.15 | 1.0 | 150 ticks |
| **Minor** | Base + 0.30 | 5.0 | 150 ticks |

A pawn must remain below a threshold for at least 2000 ticks before a break at that level can trigger. After recovery there is a 15000-tick cooldown preventing successive breakdowns.

### Mental Break Categories

**Minor Breaks:**
- Sad wander -- pawn wanders aimlessly in a daze
- Hide in room -- pawn stays in their room
- Food binge -- pawn eats excessively
- Daydream -- pawn stares into space

**Major Breaks:**
- Tantrum -- pawn destroys nearby objects
- Targeted tantrum -- pawn seeks out and destroys a specific item
- Insulting spree -- pawn insults everyone nearby
- Corpse obsession -- pawn hauls a corpse to a public area
- Jailbreak -- imprisoned pawn attempts escape

**Extreme Breaks:**
- Berserk -- pawn attacks anything nearby
- Catatonic breakdown -- pawn becomes incapacitated
- Psychotic wandering -- pawn wanders off the map
- Fire starting spree -- pawn sets fires (pyromaniacs only)
- Murderous rage -- pawn targets a specific colonist
- Slaughter animals -- pawn kills colony animals

### Triggering Mental States From Code

```csharp
// Start a mental state on a pawn
pawn.mindState.mentalStateHandler.TryStartMentalState(
    MentalStateDefOf.Berserk,
    reason: "was provoked",
    forceWake: true,
    causedByMood: false,
    otherPawn: instigator
);

// End a mental state
pawn.mindState.mentalStateHandler.CurState?.RecoverFromState();

// Check current mental state
MentalState curState = pawn.MentalState;
if (curState != null)
{
    MentalStateDef def = curState.def;
    bool isAggro = def.category == MentalStateCategory.Aggro;
}
```

## Lord System

The **Lord** system coordinates group behaviors -- situations where multiple pawns need to act in concert. Raids, parties, caravans, sieges, and trade visits all use Lords.

### Architecture

```
Lord (coordinator)
  └─ LordJob (state machine definition)
       └─ StateGraph
            ├─ LordToil (behavior state)
            │    └─ DutyDef → assigned to each pawn
            ├─ Transition (state change rule)
            │    ├─ Trigger (condition)
            │    ├─ PreActions
            │    └─ PostActions
            └─ LordToil (another state)
```

### LordJob

A `LordJob` defines the state machine for a group activity. It creates a `StateGraph` of `LordToil` states connected by `Transition` rules.

```csharp
public class LordJob_CustomRaid : LordJob
{
    private IntVec3 targetPoint;

    public LordJob_CustomRaid() { } // Required for save/load

    public LordJob_CustomRaid(IntVec3 targetPoint)
    {
        this.targetPoint = targetPoint;
    }

    public override StateGraph CreateGraph()
    {
        StateGraph graph = new StateGraph();

        // Define states (LordToils)
        LordToil_AssaultColony assault = new LordToil_AssaultColony();
        graph.AddToil(assault);

        LordToil_ExitMap exit = new LordToil_ExitMap(
            LocomotionUrgency.Jog, canDig: false);
        graph.AddToil(exit);

        // Define transition: assault → exit after time
        Transition timeoutTransition = new Transition(assault, exit);
        timeoutTransition.AddTrigger(
            new Trigger_TicksPassed(GenDate.TicksPerDay));
        timeoutTransition.AddPreAction(
            new TransitionAction_Message("Raiders are leaving!"));
        graph.AddTransition(timeoutTransition);

        // Define transition: assault → exit on heavy losses
        Transition lossTransition = new Transition(assault, exit);
        lossTransition.AddTrigger(
            new Trigger_FractionPawnsLost(0.5f));
        lossTransition.AddPreAction(
            new TransitionAction_Message("Raiders are fleeing!"));
        graph.AddTransition(lossTransition);

        // Starting state
        graph.StartingToil = assault;

        return graph;
    }

    public override void ExposeData()
    {
        base.ExposeData();
        Scribe_Values.Look(ref targetPoint, "targetPoint");
    }
}
```

### LordToil

A `LordToil` represents one behavioral state within a LordJob. It assigns duties to the Lord's pawns.

```csharp
public class LordToil_CustomBehavior : LordToil
{
    private IntVec3 focusPoint;

    public LordToil_CustomBehavior(IntVec3 focusPoint)
    {
        this.focusPoint = focusPoint;
    }

    public override void UpdateAllDuties()
    {
        // Assign a duty to every pawn in this Lord
        foreach (Pawn pawn in lord.ownedPawns)
        {
            pawn.mindState.duty = new PawnDuty(
                MyDutyDefOf.DefendCustomPoint, focusPoint);
            pawn.mindState.duty.radius = 10f;
        }
    }

    public override void LordToilTick()
    {
        base.LordToilTick();
        // Called every tick while in this state
    }

    public override void Cleanup()
    {
        base.Cleanup();
        // Called when leaving this toil
    }
}
```

### Vanilla LordJob Examples

| LordJob | Purpose |
|---------|---------|
| `LordJob_AssaultColony` | Hostile raid with sapper/assault/exit states |
| `LordJob_Joinable_Party` | Social gathering with timeout |
| `LordJob_VisitColony` | Friendly faction visit |
| `LordJob_DefendPoint` | Guard a location |
| `LordJob_StageThenAttack` | Stage at edge then assault |
| `LordJob_Siege` | Build fortifications then attack |
| `LordJob_TradeWithColony` | Trader caravan visit |

### Triggers

Triggers are conditions that cause transitions between LordToils.

| Trigger | Condition |
|---------|-----------|
| `Trigger_TicksPassed` | After N ticks elapsed |
| `Trigger_PawnKilled` | When a Lord member is killed |
| `Trigger_FractionPawnsLost` | When fraction of pawns lost exceeds threshold |
| `Trigger_TickCondition` | Custom per-tick condition check |
| `Trigger_PawnHarmed` | When a Lord member takes damage |
| `Trigger_PawnLost` | When a member is lost (killed, downed, kidnapped) |
| `Trigger_BecameNonHostileToPlayer` | When faction becomes non-hostile |
| `Trigger_UrgentlyHungry` | When a member is urgently hungry |
| `Trigger_ChanceOnSignal` | Random chance on a signal string |
| `Trigger_Signal` | On a specific signal |
| `Trigger_Memo` | On a memo string |

### Transition Actions

```csharp
// Pre-actions: run before the toil changes
transition.AddPreAction(new TransitionAction_Message("Something happened!"));
transition.AddPreAction(new TransitionAction_SetBurningCount());

// Post-actions: run after the toil changes
transition.AddPostAction(new TransitionAction_EndAllJobs());
transition.AddPostAction(new TransitionAction_WakeAll());
```

### Creating a Lord From Code

```csharp
// Create and start a Lord with a LordJob
LordJob lordJob = new LordJob_CustomRaid(targetCell);
Lord lord = LordMaker.MakeNewLord(
    faction, lordJob, map, pawns);

// Add a pawn to an existing Lord
lord.AddPawn(newPawn);

// Remove a pawn
lord.Notify_PawnLost(pawn, PawnLostCondition.ForcedByPlayerAction);
```

## Duty System

Duties are individual pawn behavior assignments within a Lord. Each `PawnDuty` combines a `DutyDef` with focus targets and parameters.

### DutyDef

```xml
<DutyDef>
  <defName>MyCustomDuty</defName>
  <thinkNode Class="ThinkNode_Priority">
    <subNodes>
      <li Class="MyMod.JobGiver_CustomDutyWork">
        <inBedTimes>false</inBedTimes>
      </li>
      <li Class="JobGiver_WanderNearDutyLocation">
        <wanderRadius>5</wanderRadius>
      </li>
    </subNodes>
  </thinkNode>
  <constantThinkNode Class="ThinkNode_Priority">
    <subNodes>
      <li Class="JobGiver_ConfigurableHostilityResponse" />
    </subNodes>
  </constantThinkNode>
</DutyDef>
```

### PawnDuty

```csharp
// Assign a duty to a pawn
PawnDuty duty = new PawnDuty(DutyDefOf.Defend, focusCell);
duty.radius = 15f;
duty.focusSecond = secondaryTarget;
pawn.mindState.duty = duty;

// Check pawn's current duty
if (pawn.mindState.duty?.def == DutyDefOf.Defend)
{
    IntVec3 guardPoint = pawn.mindState.duty.focus.Cell;
}
```

## AI for Different Pawn Types

### Animals

Animals use the `Animal` ThinkTreeDef with simpler behavior:

- **Tame animals:** Follow master, haul, rescue, attack trained targets
- **Wild animals:** Wander in herds, flee from threats, hunt prey
- **Manhunter:** Actively attack colony (triggered by events)
- **Trained intelligence gates:** Only animals above certain intelligence thresholds can learn certain tasks

### Mechanoids

Mechanoids use specialized ThinkTrees:

- No needs (food, rest, joy) -- purely combat-focused
- Dormant until disturbed or commanded
- In vanilla, controlled via the mechanitor system (Biotech DLC)
- Use `LordJob_MechanoidsDefendShip` or `LordJob_AssaultColony`

### Hostile Pawns

Hostile pawn AI is driven by the Lord system:

- Raids use `LordJob_AssaultColony` with assault/sapper/exit transitions
- Sieges use `LordJob_Siege` (build, bombard, then assault)
- Sappers pathfind through walls toward valuable targets
- Hostile pawns use `DutyDefOf.AssaultColony` with optional flee behaviors

### Wandering Behavior

```csharp
// Wander near a point
public class JobGiver_WanderCustom : JobGiver_Wander
{
    public JobGiver_WanderCustom()
    {
        wanderRadius = 7f;
        ticksBetweenWandersRange = new IntRange(125, 200);
        locomotionUrgency = LocomotionUrgency.Amble;
    }

    protected override IntVec3 GetWanderRoot(Pawn pawn)
    {
        // Return the center point to wander around
        if (pawn.mindState.duty != null)
            return pawn.mindState.duty.focus.Cell;
        return pawn.Position;
    }
}
```

## Debugging AI Behavior

RimWorld's dev mode provides tools for AI debugging:

- **Draw Lords** -- visualizes Lord ownership and duty assignments
- **Log Lord Toil Transitions** -- logs when transitions fire
- **Debug inspector** -- shows current job, mental state, and ThinkTree path
- **God Mode + Debug actions** -- force mental states, assign jobs

```csharp
// Useful debug logging
Log.Message($"[{pawn.LabelShort}] Current job: {pawn.CurJob?.def.defName}");
Log.Message($"[{pawn.LabelShort}] Mental state: {pawn.MentalState?.def.defName}");
Log.Message($"[{pawn.LabelShort}] Duty: {pawn.mindState.duty?.def.defName}");
Log.Message($"[{pawn.LabelShort}] Lord: {pawn.GetLord()?.LordJob?.GetType().Name}");
```

## Practical Patterns

### Injecting Custom Behavior via ThinkTree Patching

```xml
<!-- Patch an existing ThinkTree to add a custom JobGiver -->
<Operation Class="PatchOperationAdd">
  <xpath>/Defs/ThinkTreeDef[defName="Humanlike"]/thinkRoot/subNodes</xpath>
  <value>
    <li Class="MyMod.JobGiver_MyCustomBehavior">
      <inBedTimes>false</inBedTimes>
    </li>
  </value>
</Operation>
```

### Creating a Custom Group Event

```csharp
// Start a party-like gathering at a spot
public static void StartCustomGathering(Map map, IntVec3 spot, List<Pawn> participants)
{
    LordJob_CustomGathering lordJob = new LordJob_CustomGathering(spot);
    Lord lord = LordMaker.MakeNewLord(
        Faction.OfPlayer, lordJob, map, participants);
}
```
