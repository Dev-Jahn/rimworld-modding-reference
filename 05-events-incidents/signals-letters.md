# Signals and Letters

RimWorld uses two complementary notification systems: **signals** for internal game-logic communication and **letters** (plus **messages**) for player-facing notifications.

## Signal System

Signals are RimWorld's internal event bus. They allow game systems to communicate loosely -- a quest part can react to a pawn being killed without directly referencing the code that processes pawn death.

### Signal Structure

A signal is a simple string identifier, optionally carrying typed data via `SignalArgs` (a collection of `NamedArgument` key-value pairs).

```csharp
// Signal format: "tag.event" or more complex dotted paths
// Examples:
//   "Pawn.Killed"
//   "quest123.TriggerActivated"
//   "Faction.BecameHostile"
```

### SignalArgs and NamedArgument

```csharp
public struct NamedArgument
{
    public object arg;   // The value (any type)
    public string label; // The key name

    // Implicit conversion from common types
    public static implicit operator NamedArgument(Thing t);
    public static implicit operator NamedArgument(int i);
}

// Usage:
SignalArgs args = new SignalArgs();
args.Add(pawn.Named("SUBJECT"));
args.Add(killer.Named("INSTIGATOR"));
```

### Sending Signals

Signals are sent through `Find.SignalManager`:

```csharp
// Send a simple signal (no data)
Find.SignalManager.SendSignal(new Signal("mySignalTag"));

// Send a signal with arguments
SignalArgs args = new SignalArgs(pawn.Named("SUBJECT"));
Find.SignalManager.SendSignal(new Signal("pawn.killed", args));
```

### Receiving Signals

Any class implementing `ISignalReceiver` can register with the `SignalManager` to receive signals:

```csharp
public interface ISignalReceiver
{
    void Notify_SignalReceived(Signal signal);
}
```

Receivers register and unregister:

```csharp
Find.SignalManager.RegisterReceiver(this);
Find.SignalManager.DeregisterReceiver(this);
```

### SignalManager

The `SignalManager` maintains a list of `ISignalReceiver` instances and dispatches signals to all registered receivers:

```csharp
public class SignalManager
{
    private List<ISignalReceiver> receivers;

    public void RegisterReceiver(ISignalReceiver receiver);
    public void DeregisterReceiver(ISignalReceiver receiver);
    public void SendSignal(Signal signal);
}
```

When `SendSignal` is called, it iterates through all receivers and calls `Notify_SignalReceived` on each. Receivers filter by checking `signal.tag` to decide whether to act.

### Common Signal Tags

| Signal Tag | Emitted When |
|---|---|
| `Pawn.Killed` | A pawn dies |
| `Pawn.Downed` | A pawn is downed |
| `Pawn.Recruited` | A pawn is recruited |
| `Pawn.ChangedFaction` | A pawn changes faction |
| `Pawn.Banished` | A pawn is banished |
| `Thing.Destroyed` | A thing is destroyed |
| `Faction.BecameHostile` | A faction becomes hostile |
| `Faction.BecameAlly` | A faction becomes an ally |
| `Map.Generated` | A map is generated |
| `ShuttleSentSatisfied` | Shuttle loading request met |

### Quest Signal Usage

Quests are the heaviest users of the signal system. Each `QuestPart` listens for specific signals and reacts accordingly. Signal tags in quests are typically constructed with unique prefixes:

```csharp
string signalTag = QuestUtility.QuestSignalTag(quest) + ".PawnKilled";
// e.g., "quest_42.PawnKilled"
```

---

## Letter System

Letters are the primary way RimWorld communicates events to the player. They appear as clickable icons on the right side of the screen and can be archived for later reading.

### LetterDef

`LetterDef` defines the visual appearance and behavior of a letter type.

### Built-in Letter Types

| DefName | Color | Behavior | Usage |
|---|---|---|---|
| `NeutralEvent` | White | Standard notification | Eclipses, visitors, misc events |
| `ThreatBig` | Red | Pauses game, urgent flash | Raids, mech clusters, sieges |
| `ThreatSmall` | Orange/Yellow | Attention-getting | Manhunters, small threats |
| `PositiveEvent` | Blue | Positive tone | Wanderer joins, trade opportunities |
| `NegativeEvent` | Dark red | Negative but not urgent | Disease, relationship breakdowns |
| `Death` | Grey/black | Somber | Colonist death |
| `RitualOutcomePositive` | Gold | Ritual success | Successful rituals (Ideology) |
| `RitualOutcomeNegative` | Dark | Ritual failure | Failed rituals (Ideology) |
| `AcceptVisitors` | Blue | Choice required | Visitor acceptance |
| `BetrayVisitors` | Red | Choice required | Visitor betrayal option |
| `NewQuest` | Blue | Quest notification | New quest available |
| `ChoiceLetter` | White | Has dialog choices | Ransom demands, special events |
| `BundleLetter` | White | Contains multiple items | Multiple notifications combined |

### Letter Class Hierarchy

```
Letter (abstract base)
  |
  +-- StandardLetter
  |     Basic letter with text and look targets
  |
  +-- ChoiceLetter (abstract)
  |     |  Letter with interactive choices
  |     |
  |     +-- ChoiceLetter_RansomDemand
  |     |     Ransom payment dialog
  |     |
  |     +-- ChoiceLetter_AcceptJoiner
  |     |     Accept/reject a joining pawn
  |     |
  |     +-- ChoiceLetter_AcceptVisitors
  |     |     Accept/reject visitors
  |     |
  |     +-- ChoiceLetter_ItemStashFeeDemand
  |           Pay fee for item stash location
  |
  +-- BundleLetter
        Contains multiple sub-letters
```

### Letter Base Class

```csharp
public abstract class Letter : IArchivable, ILoadReferenceable, IExposable
{
    public int ID;
    public LetterDef def;
    public string label;
    public LookTargets lookTargets;
    public Faction relatedFaction;
    public int arrivalTick;

    // Whether the letter should appear in the letter stack
    public bool CanShowInLetterStack { get; }

    // Abstract methods subclasses must implement
    public abstract string GetMouseoverText();
    public abstract void OpenLetter();

    // Virtual hooks
    public virtual void Received() { }    // Called when letter arrives
    public virtual void Removed() { }     // Called when dismissed
}
```

### ChoiceLetter

`ChoiceLetter` extends `Letter` to add interactive dialog options:

```csharp
public abstract class ChoiceLetter : Letter
{
    public string text;
    public DiaNode diaNode;
    public Quest quest;
    public int disappearAtTick = -1;  // Auto-dismiss timer

    public virtual IEnumerable<DiaOption> Choices { get; }

    public void StartTimeout(int ticks)
    {
        disappearAtTick = Find.TickManager.TicksGame + ticks;
    }

    public override void OpenLetter()
    {
        // Shows dialog with text and choices
        DiaNode node = new DiaNode(text);
        foreach (DiaOption option in Choices)
        {
            node.options.Add(option);
        }
        Find.WindowStack.Add(new Dialog_NodeTree(node));
    }
}
```

### ChoiceLetter_RansomDemand Example

```csharp
public class ChoiceLetter_RansomDemand : ChoiceLetter
{
    public Map map;
    public Faction faction;
    public Pawn kidnapped;
    public int fee;

    public override IEnumerable<DiaOption> Choices
    {
        get
        {
            // Option 1: Pay the ransom
            if (map != null && map.IsPlayerHome
                && TradeUtility.ColonyHasEnoughSilver(map, fee))
            {
                yield return new DiaOption("AcceptRansom".Translate())
                {
                    action = delegate
                    {
                        // Deduct silver, return kidnapped pawn
                        TradeUtility.LaunchSilver(map, fee);
                        // Generate return event...
                    },
                    resolveTree = true
                };
            }

            // Option 2: Reject
            yield return new DiaOption("RejectRansom".Translate())
            {
                resolveTree = true
            };

            // Postpone
            yield return DiaOption.DefaultOK;
        }
    }
}
```

---

## LetterStack

The `LetterStack` manages all currently visible letters.

### Key Methods

```csharp
public class LetterStack : IExposable
{
    // Receive a pre-constructed letter
    public void ReceiveLetter(Letter let, string debugInfo = null);

    // Convenience: create and receive a StandardLetter
    public void ReceiveLetter(
        string label,
        string text,
        LetterDef textLetterDef,
        LookTargets lookTargets = null,
        Faction relatedFaction = null,
        Quest quest = null,
        List<ThingDef> hyperlinkThingDefs = null,
        string debugInfo = null);

    // Remove a letter from the stack
    public void RemoveLetter(Letter let);

    // All currently visible letters
    public List<Letter> LettersListForReading { get; }

    // Called each tick: auto-dismiss expired choice letters
    public void LetterStackTick();

    // Called each frame: render letters and handle interaction
    public void LettersOnGUI(float baseY);
}
```

### Sending Letters from an IncidentWorker

```csharp
protected override bool TryExecuteWorker(IncidentParms parms)
{
    Map map = (Map)parms.target;

    // Option 1: Use the built-in helper (uses def.letterLabel, etc.)
    SendStandardLetter(
        new TargetInfo(someCell, map),
        parms.faction);

    // Option 2: Send a custom letter directly
    Find.LetterStack.ReceiveLetter(
        "My Custom Event",
        "Something interesting has happened at the colony.",
        LetterDefOf.NeutralEvent,
        new LookTargets(someCell, map));

    // Option 3: Send a choice letter
    var choiceLetter = (ChoiceLetter_RansomDemand)
        LetterMaker.MakeLetter(def.letterDef);
    choiceLetter.label = "Ransom Demand";
    choiceLetter.text = "Pay 500 silver to get your colonist back.";
    choiceLetter.kidnapped = kidnappedPawn;
    choiceLetter.fee = 500;
    choiceLetter.StartTimeout(60000); // ~1 game day
    Find.LetterStack.ReceiveLetter(choiceLetter);

    return true;
}
```

### Letter Behavior on Receive

When `ReceiveLetter` is called:

1. The letter is added to the visible stack.
2. An arrival sound plays (based on `LetterDef`).
3. Depending on the `LetterDef` and player settings:
   - **ThreatBig**: Game pauses automatically.
   - **Others**: Game may slow down based on user preference.
4. The letter button animates (falls in from above, bounces).
5. The letter's `Received()` method is called.

---

## Message System

`Messages` provides simpler, transient on-screen notifications that do not require player interaction. They appear at the top of the screen and fade after a few seconds.

### MessageTypeDef

| DefName | Description |
|---|---|
| `PositiveEvent` | Good news (green tint) |
| `NeutralEvent` | Neutral notification (white) |
| `NegativeEvent` | Bad news (red tint) |
| `NegativeHealthEvent` | Health problem (red, health icon) |
| `SituationResolved` | Issue resolved (blue) |
| `TaskCompletion` | Task finished (blue) |
| `PawnDeath` | Colonist died (somber) |
| `ThreatBig` | Major threat (red, urgent) |
| `ThreatSmall` | Minor threat (orange) |
| `RejectInput` | Invalid player action (neutral) |
| `SilentInput` | Silent/no notification |

### Sending Messages

```csharp
// Simple message
Messages.Message(
    "Construction complete.",
    MessageTypeDefOf.TaskCompletion);

// Message with a look target (player can click to jump to location)
Messages.Message(
    "A colonist is starving!",
    pawn,
    MessageTypeDefOf.NegativeEvent);

// Message with multiple look targets
Messages.Message(
    "Trade caravan has arrived.",
    new LookTargets(new List<Thing> { trader1, trader2 }),
    MessageTypeDefOf.PositiveEvent);

// Historical message (appears in message log)
Messages.Message(
    "Colony founded.",
    MessageTypeDefOf.PositiveEvent,
    historical: true);
```

### Letters vs. Messages

| Feature | Letter | Message |
|---|---|---|
| Persistence | Stays until dismissed or archived | Fades after seconds |
| Interaction | Click to open, may have choices | Click to jump to target |
| Archive | Saved in history tab | Only if `historical: true` |
| Game pause | ThreatBig pauses game | Never pauses |
| Urgency | High (right-side panel) | Low (top of screen) |
| Use case | Important events | Status updates, minor info |

---

## Creating a Custom Choice Letter

### Step 1: Letter Class

```csharp
using System.Collections.Generic;
using RimWorld;
using Verse;

namespace MyMod
{
    public class ChoiceLetter_Ultimatum : ChoiceLetter
    {
        public Faction demandingFaction;
        public int silverDemand;
        public int daysToComply;

        public override IEnumerable<DiaOption> Choices
        {
            get
            {
                Map map = Find.AnyPlayerHomeMap;

                // Option 1: Pay tribute
                DiaOption payOption = new DiaOption(
                    "Pay " + silverDemand + " silver")
                {
                    action = delegate
                    {
                        TradeUtility.LaunchSilver(map, silverDemand);
                        demandingFaction.TryAffectGoodwillWith(
                            Faction.OfPlayer, 15);
                        Messages.Message(
                            "Tribute paid. Relations improved.",
                            MessageTypeDefOf.PositiveEvent);
                    },
                    resolveTree = true
                };

                if (!TradeUtility.ColonyHasEnoughSilver(map, silverDemand))
                {
                    payOption.Disable("Not enough silver.");
                }
                yield return payOption;

                // Option 2: Refuse
                yield return new DiaOption("Refuse their demands")
                {
                    action = delegate
                    {
                        demandingFaction.TryAffectGoodwillWith(
                            Faction.OfPlayer, -30);
                        Messages.Message(
                            "You refused. They are not happy.",
                            MessageTypeDefOf.NegativeEvent);
                    },
                    resolveTree = true
                };

                // Option 3: Postpone
                yield return DiaOption.DefaultOK;
            }
        }

        public override void ExposeData()
        {
            base.ExposeData();
            Scribe_References.Look(ref demandingFaction, "demandingFaction");
            Scribe_Values.Look(ref silverDemand, "silverDemand");
            Scribe_Values.Look(ref daysToComply, "daysToComply");
        }
    }
}
```

### Step 2: LetterDef (Optional Custom Type)

Most custom letters can reuse existing `LetterDef`s. If you need a fully custom type:

```xml
<LetterDef>
  <defName>MyMod_Ultimatum</defName>
  <label>ultimatum</label>
  <letterClass>MyMod.ChoiceLetter_Ultimatum</letterClass>
  <color>(0.8, 0.2, 0.2)</color>
  <flashColor>(1.0, 0.3, 0.3)</flashColor>
  <bounceAmount>0.12</bounceAmount>
  <arriveSound>LetterArrive_BadUrgent</arriveSound>
  <pauseIfPauseOnUrgentLetter>true</pauseIfPauseOnUrgentLetter>
</LetterDef>
```

### Step 3: Send from IncidentWorker

```csharp
protected override bool TryExecuteWorker(IncidentParms parms)
{
    Faction faction = parms.faction;

    ChoiceLetter_Ultimatum letter = new ChoiceLetter_Ultimatum();
    letter.def = LetterDefOf.NegativeEvent; // or custom LetterDef
    letter.label = "Ultimatum from " + faction.Name;
    letter.text = faction.Name + " demands " + silverAmount
        + " silver within " + daysToComply + " days.";
    letter.demandingFaction = faction;
    letter.silverDemand = silverAmount;
    letter.daysToComply = daysToComply;
    letter.StartTimeout(daysToComply * 60000);

    Find.LetterStack.ReceiveLetter(letter);
    return true;
}
```

---

## Signal-Letter Integration in Quests

Quests commonly use signals to trigger letters:

```csharp
public class QuestPart_SendLetter : QuestPart
{
    public string inSignal;
    public Letter letter;

    public override void Notify_QuestSignalReceived(Signal signal)
    {
        if (signal.tag == inSignal)
        {
            Find.LetterStack.ReceiveLetter(letter);
        }
    }
}
```

This pattern connects the signal system (internal game events) with the letter system (player notifications), forming the backbone of quest progression feedback.

---

## Harmony Patching Letters

### Intercept All Letters

```csharp
[HarmonyPatch(typeof(LetterStack),
              nameof(LetterStack.ReceiveLetter),
              new Type[] { typeof(Letter), typeof(string) })]
public static class Patch_ReceiveLetter
{
    public static bool Prefix(Letter let)
    {
        // Filter or modify letters before display
        Log.Message($"Letter received: {let.label} ({let.def.defName})");
        return true; // false to suppress the letter
    }
}
```

### Intercept Messages

```csharp
[HarmonyPatch(typeof(Messages), nameof(Messages.Message),
              new Type[] { typeof(string), typeof(MessageTypeDef), typeof(bool) })]
public static class Patch_Message
{
    public static void Prefix(string text, MessageTypeDef def)
    {
        Log.Message($"Game message: {text} ({def.defName})");
    }
}
```
