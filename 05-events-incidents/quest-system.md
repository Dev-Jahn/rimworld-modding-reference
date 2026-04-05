# Quest System

RimWorld's quest system (introduced in version 1.1, expanded in Royalty and Ideology) provides structured, multi-step event chains with rewards, timers, and branching logic. It is built on a generation pipeline that transforms `QuestScriptDef` (XML templates) into runtime `Quest` objects via `QuestNode` processing and the `Slate` variable system.

## Architecture Overview

```
QuestScriptDef (XML definition)
  |
  v
QuestGen.Generate()
  |  Populates Slate with initial values (map, points)
  v
QuestNode tree execution
  |  Each node: TestRunInt() then RunInt()
  |  Modifies Slate, creates QuestParts
  v
Quest (runtime object)
  |  Contains List<QuestPart>
  |  Listens for signals
  v
QuestParts execute behavior
  |  React to signals
  |  Spawn things, track timers, send letters
  v
Quest completion/failure
```

---

## Quest Class

The `Quest` class is the runtime representation of an active or completed quest.

### Key Fields and Properties

| Field | Type | Description |
|---|---|---|
| `id` | `int` | Unique quest identifier |
| `name` | `string` | Display name |
| `description` | `string` | Full quest description |
| `parts` | `List<QuestPart>` | All logic blocks that make up this quest |
| `challengeRating` | `int` | 1-5 star difficulty rating |
| `ticksUntilAcceptanceExpiry` | `int` | Time before the quest offer expires |
| `charity` | `bool` | Whether this is a charity quest (no reward) |
| `dismissed` | `bool` | Whether the player dismissed this quest |
| `root` | `QuestScriptDef` | The script that generated this quest |
| `State` | `QuestState` | Current state (NotYetAccepted, Ongoing, Ended) |
| `EverAccepted` | `bool` | Whether the player ever accepted this quest |

### QuestState Enum

```csharp
public enum QuestState
{
    NotYetAccepted,  // Offered but not yet accepted
    Ongoing,         // In progress
    EndedOfferExpired,
    EndedSuccess,
    EndedFailed,
    EndedUnknownOutcome
}
```

### Quest Lifecycle

```
1. QuestGen.Generate() creates the Quest from a QuestScriptDef
2. Quest appears in the quest tab as "Not Yet Accepted"
3. Player accepts -> State = Ongoing, QuestParts activate
4. QuestParts listen for signals and drive quest logic
5. Success/failure conditions trigger -> State = Ended*
6. Rewards/penalties distributed
7. Quest archived
```

---

## QuestScriptDef

`QuestScriptDef` is the root XML definition for a quest template. It contains the `root` QuestNode that generates the quest at runtime.

### Key Fields

| Field | Type | Description |
|---|---|---|
| `root` | `QuestNode` | The root node of the quest generation tree |
| `rootSelectionWeight` | `float` | Weight for random quest selection (natural quests) |
| `rootMinPoints` | `float` | Minimum threat points required to generate |
| `defaultChallengeRating` | `int` | Default difficulty stars (1-5) |
| `isRootSpecial` | `bool` | If true, this quest is not randomly generated |
| `expireDaysRange` | `FloatRange` | How long the quest offer lasts |
| `canGiveRoyalFavor` | `bool` | Whether rewards can include royal favor |
| `questDescriptionRules` | `RulePack` | Grammar rules for description generation |
| `questNameRules` | `RulePack` | Grammar rules for name generation |

### Natural Quest Selection

When the game wants to generate a random ("natural") quest:

1. Consider all `QuestScriptDef`s in `DefDatabase<QuestScriptDef>`.
2. Weight by `rootSelectionWeight` (higher = more likely).
3. Filter by `rootMinPoints` against current threat points.
4. For the selected script, run `root.TestRunInt()` with an emulated Slate.
5. If the test run passes, call `root.RunInt()` to generate the actual quest.

### XML Example

```xml
<QuestScriptDef>
  <defName>OpportunitySite_BanditCamp</defName>
  <rootSelectionWeight>1.0</rootSelectionWeight>
  <rootMinPoints>100</rootMinPoints>
  <defaultChallengeRating>2</defaultChallengeRating>
  <expireDaysRange>4~8</expireDaysRange>

  <root Class="QuestNode_Sequence">
    <nodes>
      <!-- Set up slate variables -->
      <li Class="QuestNode_GetMap" />

      <li Class="QuestNode_Set">
        <name>factionOfPlayer</name>
        <value>$PlayerFaction</value>
      </li>

      <!-- Generate the site -->
      <li Class="QuestNode_GenerateSite">
        <sitePartDefs>
          <li>BanditCamp</li>
        </sitePartDefs>
      </li>

      <!-- Set up quest parts -->
      <li Class="QuestNode_SendLetter">
        <letterDef>NewQuest</letterDef>
        <label>Bandit Camp Discovered</label>
        <text>A bandit camp has been discovered nearby.</text>
      </li>

      <!-- Timer for expiration -->
      <li Class="QuestNode_Delay">
        <delayTicks>$expireTicks</delayTicks>
        <inSignalEnable>quest.accepted</inSignalEnable>
        <node Class="QuestNode_Sequence">
          <nodes>
            <li Class="QuestNode_End">
              <outcome>Fail</outcome>
            </li>
          </nodes>
        </node>
      </li>

      <!-- Rewards -->
      <li Class="QuestNode_RewardChoice">
        <choices>
          <li>
            <rewards>
              <li Class="QuestNode_Reward_Silver">
                <silverCount>$rewardSilver</silverCount>
              </li>
            </rewards>
          </li>
        </choices>
      </li>
    </nodes>
  </root>
</QuestScriptDef>
```

---

## Slate (Variable System)

The `Slate` is a `Dictionary<string, object>` that serves as the data transport layer during quest generation. QuestNodes read from and write to the Slate to pass information between generation steps.

### Key Operations

```csharp
public class Slate
{
    // Get a value by key
    public T Get<T>(string name, T defaultValue = default);

    // Set a value
    public void Set<T>(string name, T value);

    // Check if a key exists
    public bool Exists(string name);

    // Remove a key
    public void Remove(string name);

    // Get all keys
    public IEnumerable<string> AllVars();
}
```

### Standard Slate Variables

These variables are typically populated before quest generation begins:

| Variable | Type | Description |
|---|---|---|
| `map` | `Map` | The target map for the quest |
| `points` | `float` | Threat/reward points budget |
| `playerFaction` | `Faction` | The player's faction |
| `population` | `int` | Current colonist count |

### SlateRef

`SlateRef<T>` is a typed reference to a Slate variable that can be used in QuestNode fields. It resolves at runtime:

```csharp
public class SlateRef<T>
{
    private string slateVar;  // Reference like "$variableName"
    private T fixedValue;     // Or a fixed value

    public T GetValue(Slate slate);
    public void TryGetValue(Slate slate, out T value, out bool found);
}
```

In XML, a Slate reference uses the `$` prefix:

```xml
<li Class="QuestNode_Set">
  <name>rewardSilver</name>
  <value>$points</value>  <!-- References the "points" slate variable -->
</li>
```

---

## QuestNode

QuestNodes are the building blocks of quest generation. They execute during `QuestGen.Generate()` to populate the Slate and create QuestParts.

### Base Class

```csharp
public abstract class QuestNode
{
    // Test whether this node can execute successfully
    // Used for pre-validation before actual generation
    public bool TestRun(Slate slate)
    {
        return TestRunInt(slate);
    }

    // Execute this node to generate quest content
    public void Run()
    {
        RunInt();
    }

    // Override these in subclasses
    protected virtual bool TestRunInt(Slate slate) { return true; }
    protected abstract void RunInt();
}
```

### QuestNode Categories

QuestNodes serve two purposes:

1. **Slate-Modifiers**: Manipulate data in the Slate for later nodes to consume.
2. **QuestPart-Generators**: Create `QuestPart` instances and add them to the quest.

### Common QuestNodes

#### Control Flow

| QuestNode | Description |
|---|---|
| `QuestNode_Sequence` | Executes child nodes in order |
| `QuestNode_RandomNode` | Picks one random child node to execute |
| `QuestNode_Conditional` | Executes child node only if condition is met |
| `QuestNode_ConditionalRandom` | Random execution with probability |

#### Slate Manipulation

| QuestNode | Description |
|---|---|
| `QuestNode_Set` | Set a Slate variable to a value |
| `QuestNode_GetMap` | Find a suitable map and store in Slate |
| `QuestNode_GetFaction` | Find a suitable faction and store in Slate |
| `QuestNode_GetPawn` | Find or generate a pawn |
| `QuestNode_EvalulateSimpleCurve` | Evaluate a curve and store the result |
| `QuestNode_ManhunterPack` | Generate manhunter animal pack |

#### QuestPart Generation

| QuestNode | Description |
|---|---|
| `QuestNode_Delay` | Create a timed delay QuestPart |
| `QuestNode_SendLetter` | Send a letter when a signal fires |
| `QuestNode_SpawnThing` | Spawn a thing on the map |
| `QuestNode_SpawnPawns` | Spawn pawns |
| `QuestNode_End` | End the quest (success/failure) |
| `QuestNode_InspectString` | Add an inspect string to a thing |
| `QuestNode_AddContentsToShuttle` | Load items into a shuttle |
| `QuestNode_Signal` | Send a signal |

#### Rewards

| QuestNode | Description |
|---|---|
| `QuestNode_RewardChoice` | Offer reward choices to the player |
| `QuestNode_Reward_Silver` | Silver reward |
| `QuestNode_Reward_Items` | Item reward |
| `QuestNode_Reward_Pawn` | Pawn reward (recruit) |
| `QuestNode_Reward_Goodwill` | Faction goodwill reward |
| `QuestNode_Reward_RoyalFavor` | Royal favor reward (Royalty) |

### QuestNode_Sequence Example

```xml
<root Class="QuestNode_Sequence">
  <nodes>
    <!-- Step 1: Get the player's home map -->
    <li Class="QuestNode_GetMap" />

    <!-- Step 2: Calculate reward -->
    <li Class="QuestNode_Set">
      <name>rewardSilver</name>
      <value>500</value>
    </li>

    <!-- Step 3: Generate enemy pawns -->
    <li Class="QuestNode_GeneratePawns">
      <pawnKind>Pirate</pawnKind>
      <count>5</count>
      <storeAs>enemies</storeAs>
    </li>

    <!-- Step 4: Send notification -->
    <li Class="QuestNode_SendLetter">
      <letterDef>ThreatBig</letterDef>
      <label>Incoming Attack</label>
      <text>Pirates are attacking!</text>
      <inSignalEnable>quest.accepted</inSignalEnable>
    </li>

    <!-- Step 5: End quest on completion -->
    <li Class="QuestNode_Signal">
      <inSignal>enemies.Destroyed</inSignal>
      <node Class="QuestNode_End">
        <outcome>Success</outcome>
      </node>
    </li>
  </nodes>
</root>
```

---

## QuestPart

QuestParts are the runtime logic blocks that make up an active quest. They listen for signals and execute behavior in response.

### Base Class

```csharp
public abstract class QuestPart : IExposable
{
    public Quest quest;
    public int lastTick;

    // Called each tick while the quest is active
    public virtual void QuestPartTick() { }

    // Called when a quest-related signal is received
    public virtual void Notify_QuestSignalReceived(Signal signal) { }

    // Called when the quest state changes
    public virtual void Notify_QuestAccepted() { }
    public virtual void Notify_QuestEnded() { }

    // Cleanup
    public virtual void Cleanup() { }

    // Save/Load
    public virtual void ExposeData() { }

    // Description text for the quest UI
    public virtual string DescriptionPart { get; }
}
```

### QuestPartActivable

`QuestPartActivable` extends `QuestPart` with enable/disable lifecycle:

```csharp
public abstract class QuestPartActivable : QuestPart
{
    public string inSignalEnable;   // Signal that activates this part
    public string inSignalDisable;  // Signal that deactivates this part

    public QuestPartState State { get; }

    // Called when the part becomes active
    protected virtual void Enable(SignalArgs receivedArgs) { }

    // Called when the part is deactivated
    protected virtual void Disable() { }

    // Called when the part completes
    public void Complete(SignalArgs signalArgs = default);
}
```

### Common QuestParts

| QuestPart | Description |
|---|---|
| `QuestPart_Delay` | Sends a signal after a set number of ticks |
| `QuestPart_SpawnThing` | Spawns a thing on a map |
| `QuestPart_SpawnPawns` | Spawns pawns on arrival |
| `QuestPart_SendLetter` | Sends a letter on signal |
| `QuestPart_SendSignalOnSignal` | Relays/translates signals |
| `QuestPart_Choice` | Presents choices to the player |
| `QuestPart_RequirementsToAccept` | Conditions for quest acceptance |
| `QuestPart_EndGame` | Triggers game end condition |
| `QuestPart_PassActivable` | Passes a signal to active parts |
| `QuestPart_AddContentsToShuttle` | Shuttle loading logic |
| `QuestPart_FactionGoodwillChange` | Modify faction relations |
| `QuestPart_SetFactionRelation` | Set faction relations directly |
| `QuestPart_Filter` | Filter signals based on conditions |
| `QuestPart_DropPods` | Spawn drop pods |
| `QuestPart_JoinPlayer` | Make pawns join the player |
| `QuestPart_Leave` | Make pawns leave the map |
| `QuestPart_Hyperlinks` | Add hyperlinks to quest description |

---

## Quest Signal Flow

Signals are the glue that connects QuestParts. Each QuestPart typically listens for an "in" signal and may send an "out" signal:

```
Quest Accepted
  |
  v
"quest.accepted" signal
  |
  +-> QuestPart_Delay (listen: quest.accepted)
  |     waits 60000 ticks
  |     sends: "quest.timerExpired"
  |
  +-> QuestPart_SpawnPawns (listen: quest.accepted)
  |     spawns enemies
  |     sends: "enemies.spawned"
  |
  v
"quest.timerExpired" signal
  |
  +-> QuestPart_SendLetter (listen: quest.timerExpired)
  |     sends failure letter
  |
  +-> QuestPart_End (listen: quest.timerExpired)
        sets quest outcome = Fail
```

### Signal Tag Construction

Quest signals use a hierarchical tag format:

```csharp
// Base quest signal
string questTag = QuestUtility.QuestSignalTag(quest);
// e.g., "quest_42"

// Specific event signal
string pawnKilled = questTag + ".PawnKilled";
// e.g., "quest_42.PawnKilled"

// Thing-specific signal
string thingDestroyed = QuestUtility.ThingSignalTag(thing, quest);
```

---

## Quest Rewards

### Reward System

Quest rewards are defined via `QuestNode_RewardChoice` and `QuestPart_Choice`:

```xml
<li Class="QuestNode_RewardChoice">
  <choices>
    <!-- Option A: Silver -->
    <li>
      <rewards>
        <li Class="QuestNode_Reward_Silver">
          <silverCount>$rewardSilver</silverCount>
        </li>
      </rewards>
    </li>

    <!-- Option B: Items -->
    <li>
      <rewards>
        <li Class="QuestNode_Reward_Items">
          <totalMarketValueRange>800~1200</totalMarketValueRange>
        </li>
      </rewards>
    </li>

    <!-- Option C: Recruit a pawn -->
    <li>
      <rewards>
        <li Class="QuestNode_Reward_Pawn" />
      </rewards>
    </li>

    <!-- Option D: Goodwill -->
    <li>
      <rewards>
        <li Class="QuestNode_Reward_Goodwill">
          <faction>$askerFaction</faction>
          <goodwillChange>15</goodwillChange>
        </li>
      </rewards>
    </li>
  </choices>
</li>
```

### Reward Scaling

Reward values typically scale with the `points` Slate variable:

```xml
<li Class="QuestNode_EvalulateSimpleCurve">
  <curve>
    <points>
      <li>(100, 200)</li>
      <li>(500, 800)</li>
      <li>(1000, 1500)</li>
    </points>
  </curve>
  <value>$points</value>
  <storeAs>rewardSilver</storeAs>
</li>
```

---

## Timed Quests

Most quests use `QuestNode_Delay` / `QuestPart_Delay` for time pressure:

```xml
<!-- Expire after a set number of ticks -->
<li Class="QuestNode_Delay">
  <delayTicks>180000</delayTicks>  <!-- ~3 in-game days -->
  <inSignalEnable>quest.accepted</inSignalEnable>
  <expiryInfoPart>true</expiryInfoPart>
  <inspectStringTargets>$map</inspectStringTargets>

  <node Class="QuestNode_Sequence">
    <nodes>
      <li Class="QuestNode_SendLetter">
        <letterDef>NegativeEvent</letterDef>
        <label>Quest Expired</label>
        <text>You ran out of time.</text>
      </li>
      <li Class="QuestNode_End">
        <outcome>Fail</outcome>
      </li>
    </nodes>
  </node>
</li>
```

---

## Creating a Custom QuestPart

### Example: Track Kill Count

```csharp
using RimWorld;
using Verse;

namespace MyMod
{
    public class QuestPart_TrackKills : QuestPartActivable
    {
        public string inSignalPawnKilled;
        public string outSignalCompleted;
        public int requiredKills = 10;
        public int currentKills = 0;

        protected override void Enable(SignalArgs receivedArgs)
        {
            base.Enable(receivedArgs);
            currentKills = 0;
        }

        public override void Notify_QuestSignalReceived(Signal signal)
        {
            base.Notify_QuestSignalReceived(signal);

            if (signal.tag == inSignalPawnKilled && State == QuestPartState.Enabled)
            {
                currentKills++;

                if (currentKills >= requiredKills)
                {
                    Find.SignalManager.SendSignal(
                        new Signal(outSignalCompleted));
                    Complete();
                }
            }
        }

        public override string DescriptionPart =>
            $"Kills: {currentKills}/{requiredKills}";

        public override void ExposeData()
        {
            base.ExposeData();
            Scribe_Values.Look(ref inSignalPawnKilled, "inSignalPawnKilled");
            Scribe_Values.Look(ref outSignalCompleted, "outSignalCompleted");
            Scribe_Values.Look(ref requiredKills, "requiredKills", 10);
            Scribe_Values.Look(ref currentKills, "currentKills", 0);
        }
    }
}
```

---

## Creating a Custom QuestNode

```csharp
using RimWorld;
using RimWorld.QuestGen;
using Verse;

namespace MyMod
{
    public class QuestNode_CustomSpawnThreat : QuestNode
    {
        public SlateRef<Map> map;
        public SlateRef<float> points;
        public SlateRef<string> storeAs;

        protected override bool TestRunInt(Slate slate)
        {
            // Validate that we can run this node
            Map m = map.GetValue(slate);
            return m != null && m.IsPlayerHome;
        }

        protected override void RunInt()
        {
            Slate slate = QuestGen.slate;
            Map targetMap = map.GetValue(slate);
            float threatPoints = points.GetValue(slate);

            // Create a QuestPart that will spawn threats
            QuestPart_SpawnPawns part = new QuestPart_SpawnPawns();
            part.mapParent = targetMap.Parent;
            // Configure the part...

            // Add part to the quest being generated
            QuestGen.quest.AddPart(part);

            // Store reference in slate for later nodes
            if (storeAs.GetValue(slate) != null)
            {
                slate.Set(storeAs.GetValue(slate), part);
            }
        }
    }
}
```

### Using in XML

```xml
<li Class="MyMod.QuestNode_CustomSpawnThreat">
  <map>$map</map>
  <points>$points</points>
  <storeAs>spawnedThreat</storeAs>
</li>
```

---

## Quest Generation from Code

You can generate quests programmatically:

```csharp
// Generate from a QuestScriptDef
QuestScriptDef scriptDef = DefDatabase<QuestScriptDef>.GetNamed("MyQuestScript");
Slate slate = new Slate();
slate.Set("points", StorytellerUtility.DefaultThreatPointsNow(Find.CurrentMap));
slate.Set("map", Find.CurrentMap);

Quest quest = QuestGen.Generate(scriptDef, slate);

// Or generate purely from code without a QuestScriptDef
Quest quest = QuestUtility.GenerateQuestAndMakeAvailable(scriptDef, threatPoints);

// Make available to the player
Find.QuestManager.Add(quest);
```

### QuestManager

The `QuestManager` holds all active, offered, and completed quests:

```csharp
public class QuestManager : IExposable
{
    public List<Quest> QuestsListForReading { get; }

    public void Add(Quest quest);
    public void Remove(Quest quest);

    // Find quests by various criteria
    public Quest Get(int questId);
    public bool IsActive(Quest quest);
    public bool QuestReservesExactPawns(Quest quest, List<Pawn> pawns);
}
```

---

## Modern vs. Classic Quest Patterns

The RimWorld codebase contains two patterns for quest generation:

### Classic Pattern (Modular)

Uses many small QuestNodes that each handle one step, passing data through the Slate. This is the intended design:

```xml
<root Class="QuestNode_Sequence">
  <nodes>
    <li Class="QuestNode_GetMap" />
    <li Class="QuestNode_GetFaction">
      <storeAs>asker</storeAs>
    </li>
    <li Class="QuestNode_Set">
      <name>reward</name>
      <value>500</value>
    </li>
    <!-- ... more modular steps ... -->
  </nodes>
</root>
```

### Modern Pattern (Monolithic)

More recent vanilla quests use a single large `QuestNode_Root_*` class that generates all QuestParts directly in code, largely bypassing the Slate and modular QuestNode approach:

```xml
<root Class="QuestNode_Root_BanditCamp" />
```

The monolithic approach is simpler for complex quests but harder to extend or patch. For modding, the classic modular pattern is generally preferred because individual nodes can be replaced or patched with XPath.
