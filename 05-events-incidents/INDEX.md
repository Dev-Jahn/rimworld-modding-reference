# Events and Incidents

Reference documentation for RimWorld's event generation pipeline: how the storyteller decides what happens, how incidents are defined and fired, and how quests, game conditions, and notification systems tie together.

## Documents

| File | Topics |
|---|---|
| [incident-system.md](incident-system.md) | IncidentDef, IncidentWorker, IncidentParms, IncidentCategoryDef, IncidentQueue, FiringIncident, target types, cooldowns, custom incident implementation |
| [storyteller-system.md](storyteller-system.md) | StorytellerDef, StorytellerComp (OnOffCycle, RandomMain, CategoryMTB), threat point calculation, population intent, adaptation factor, difficulty settings, custom storyteller implementation |
| [game-conditions.md](game-conditions.md) | GameConditionDef, GameCondition base class, GameConditionManager, built-in conditions (Eclipse, ToxicFallout, HeatWave, ColdSnap, etc.), custom condition implementation |
| [signals-letters.md](signals-letters.md) | SignalManager, Signal/SignalArgs, Letter/LetterDef/LetterStack, ChoiceLetter, MessageTypeDef, Messages.Message, custom letter implementation |
| [quest-system.md](quest-system.md) | Quest, QuestScriptDef, QuestNode, Slate variable system, QuestPart, quest signals, rewards, timed quests, custom QuestPart/QuestNode implementation |

## Event Pipeline Overview

The complete flow from storyteller tick to player notification:

```
Storyteller.StorytellerTick() (every 1000 ticks)
  |
  +-> StorytellerComp.MakeIntervalIncidents()
  |     Selects incident category, calculates threat points,
  |     picks IncidentDef, yields FiringIncident
  |
  +-> Storyteller.TryFire(FiringIncident)
        |
        +-> IncidentWorker.CanFireNow(parms)
        |     Validates target, difficulty, cooldowns, population, biome
        |
        +-> IncidentWorker.TryExecute(parms)
              |
              +-> TryExecuteWorker(parms)  [custom logic]
              |     May spawn pawns, start GameCondition,
              |     generate Quest, etc.
              |
              +-> SendStandardLetter() or Find.LetterStack.ReceiveLetter()
              |     Notifies the player
              |
              +-> Messages.Message()  [optional]
                    Transient on-screen text
```

## Key Relationships

- **Storyteller** owns multiple **StorytellerComps** that generate **FiringIncidents**
- Each **FiringIncident** references an **IncidentDef** and **IncidentParms**
- **IncidentDef** specifies the **IncidentWorker** class and **IncidentCategoryDef**
- **IncidentWorker** may start a **GameCondition** via **GameConditionManager**
- **IncidentWorker** may generate a **Quest** via **QuestGen**
- **IncidentWorker** sends **Letters** and **Messages** to notify the player
- **Quests** use **QuestParts** that listen for **Signals** to drive behavior
- **Signals** connect game events to quest logic and letter delivery

## Common Modding Tasks

| Task | Where to Look |
|---|---|
| Add a new random event | [incident-system.md](incident-system.md) -- custom IncidentWorker |
| Change raid frequency | [storyteller-system.md](storyteller-system.md) -- StorytellerComp_OnOffCycle |
| Create a weather effect | [game-conditions.md](game-conditions.md) -- custom GameCondition |
| Add interactive dialogs | [signals-letters.md](signals-letters.md) -- custom ChoiceLetter |
| Build a multi-step quest | [quest-system.md](quest-system.md) -- QuestScriptDef + QuestParts |
| Intercept all events | [incident-system.md](incident-system.md) -- Harmony patch TryExecute |
| Scale difficulty | [storyteller-system.md](storyteller-system.md) -- DefaultThreatPointsNow |
| React to game events | [signals-letters.md](signals-letters.md) -- ISignalReceiver |
