# Social System

RimWorld's social system manages pawn relationships, opinions, interactions, and the resulting mood effects. For a dialogue mod like RimTalk, this system is deeply relevant since social interactions are a primary trigger for generated dialogue.

## Social Interaction Flow

```
Pawn_InteractionTracker.InteractionsTrackerTick()
  → SocialInteractionCanOccur check (proximity, capacity, etc.)
  → Select InteractionDef (weighted by RandomSelectionWeight)
  → InteractionWorker.Interacted(initiator, recipient)
      → Apply thoughts (initiatorThought, recipientThought)
      → Check socialFightBaseChance → possibly trigger fight
      → Award XP (initiatorXpGainSkill)
      → Log interaction (PlayLogEntry_Interaction)
```

Social interactions fire probabilistically between nearby pawns. The `Pawn_InteractionTracker` on each pawn ticks periodically and, if conditions are met (awake, not downed, not in mental state, another pawn nearby), attempts an interaction.

## InteractionDef

An `InteractionDef` defines a type of social interaction between two pawns.

### XML Structure

```xml
<InteractionDef>
  <defName>MyCustomInteraction</defName>
  <label>custom talk</label>
  <workerClass>MyMod.InteractionWorker_CustomTalk</workerClass>

  <!-- Visual bubble mote shown during interaction -->
  <interactionMote>Mote_Speech</interactionMote>

  <!-- Base chance of a social fight resulting from this interaction -->
  <socialFightBaseChance>0.0</socialFightBaseChance>

  <!-- Thoughts applied to initiator and recipient -->
  <initiatorThought>MyCustomThought_Initiator</initiatorThought>
  <recipientThought>MyCustomThought_Recipient</recipientThought>

  <!-- XP granted to the initiator -->
  <initiatorXpGainSkill>Social</initiatorXpGainSkill>
  <initiatorXpGainAmount>6</initiatorXpGainAmount>

  <!-- Text symbol for grammar system -->
  <symbol>customtalk</symbol>

  <!-- Log text rules for the social log -->
  <logRulesInitiator>
    <rulesStrings>
      <li>r_logentry->[INITIATOR_nameDef] chatted with [RECIPIENT_nameDef]</li>
    </rulesStrings>
  </logRulesInitiator>
  <logRulesRecipient>
    <rulesStrings>
      <li>r_logentry->[RECIPIENT_nameDef] was chatted to by [INITIATOR_nameDef]</li>
    </rulesStrings>
  </logRulesRecipient>
</InteractionDef>
```

### Key InteractionDef Fields

| Field | Type | Description |
|-------|------|-------------|
| `defName` | string | Unique identifier |
| `label` | string | Display name |
| `workerClass` | Type | C# class handling the interaction logic (default: `InteractionWorker`) |
| `interactionMote` | ThingDef | Visual bubble (speech, heart, etc.) |
| `socialFightBaseChance` | float | Base probability of social fight |
| `initiatorThought` | ThoughtDef | Thought given to the initiator |
| `recipientThought` | ThoughtDef | Thought given to the recipient |
| `initiatorXpGainSkill` | SkillDef | Skill that gains XP |
| `initiatorXpGainAmount` | int | Amount of XP gained |
| `logRulesInitiator` | RulePack | Grammar rules for log from initiator's perspective |
| `logRulesRecipient` | RulePack | Grammar rules for log from recipient's perspective |
| `symbol` | string | Symbol used in grammar resolution |

### Vanilla Interaction Types

| Interaction | Base Social Fight Chance | Opinion Effect |
|-------------|-------------------------|----------------|
| Chitchat | 0 | +2/+3 opinion (initiator/recipient) |
| Deep talk | 0 | Larger opinion boost |
| Kind words | 0 | Positive thought |
| Insult | 0.04 (4%) | -15 opinion, cap 10 |
| Slight | 0.02 (2%) | -5 opinion, cap 10 |
| Rebuff | 0 | Negative thought |
| Romance attempt | 0 | Varies (success/rebuff) |
| Marriage proposal | 0 | Varies (accept/reject) |
| Breakup | 0 | Removes romantic relation |

## InteractionWorker

The `InteractionWorker` class controls the logic behind an interaction: when it should occur and what happens when it does.

```csharp
public class InteractionWorker_CustomTalk : InteractionWorker
{
    // Controls how likely this interaction is to be selected.
    // Higher weight = more frequent.
    // Return 0 to prevent the interaction entirely.
    public override float RandomSelectionWeight(
        Pawn initiator, Pawn recipient)
    {
        // Only talk if both are colonists
        if (!initiator.IsColonist || !recipient.IsColonist)
            return 0f;

        // Base weight, modified by social skill
        float weight = 0.5f;
        weight *= initiator.GetStatValue(StatDefOf.SocialImpact);

        // More likely if opinion is positive
        float opinion = initiator.relations.OpinionOf(recipient);
        if (opinion > 0)
            weight *= 1f + opinion / 100f;

        return weight;
    }

    // Called when the interaction actually occurs
    public override void Interacted(
        Pawn initiator, Pawn recipient,
        List<RulePackDef> extraSentencePacks,
        out string letterText, out string letterLabel,
        out LetterDef letterDef, out LookTargets lookTargets)
    {
        letterText = null;
        letterLabel = null;
        letterDef = null;
        lookTargets = null;

        // Custom interaction logic
        float opinionChange = CalculateOpinionChange(initiator, recipient);

        // Apply a custom thought
        recipient.needs.mood?.thoughts?.memories
            .TryGainMemory(MyThoughtDefOf.ReceivedCustomTalk, initiator);

        // Optional: trigger a letter to the player
        if (opinionChange > 20f)
        {
            letterLabel = "Great conversation";
            letterText = $"{initiator.LabelShort} had a wonderful talk with {recipient.LabelShort}.";
            letterDef = LetterDefOf.PositiveEvent;
            lookTargets = new LookTargets(new[] { initiator, recipient });
        }
    }
}
```

### Vanilla InteractionWorker Examples

**InteractionWorker_Breakup** -- handles romantic breakups:
- `RandomSelectionWeight`: Base 0.02, reduced by 0.4x for spouses. Returns 0 if no love partner relation exists.
- `Interacted`: Removes Lover/Spouse relation, adds ExLover/ExSpouse, applies negative thoughts, handles shared bed unclaiming.

**InteractionWorker_MarriageProposal** -- handles proposals:
- `RandomSelectionWeight`: Base 0.4, requires Lover relation, neither already married, modified by relationship duration, opinion, and gender (0.2x for female initiators).
- `Interacted`: Calculates acceptance chance based on recipient's opinion (scaled -20 to +60 range, 0.9 base acceptance), either creates Fiance relation or applies rejection thoughts with 40% breakup chance.

## RelationDef and PawnRelationWorker

### RelationDef

Defines a type of relationship between two pawns.

```xml
<PawnRelationDef>
  <defName>MyCustomRelation</defName>
  <label>mentor</label>
  <labelFemale>mentor</labelFemale>
  <importance>200</importance>
  <workerClass>MyMod.PawnRelationWorker_Mentor</workerClass>
  <opinionOffset>15</opinionOffset>

  <!-- Thought when this related pawn dies -->
  <diedThought>MyPawnDied_Mentor</diedThought>
  <diedThoughtFemale>MyPawnDied_Mentor</diedThoughtFemale>

  <!-- Thought when colonist is sold -->
  <soldThought>MySoldMyMentor</soldThought>
</PawnRelationDef>
```

### Key RelationDef Fields

| Field | Type | Description |
|-------|------|-------------|
| `label` / `labelFemale` | string | Display name |
| `importance` | int | Used for sorting in UI |
| `workerClass` | Type | PawnRelationWorker subclass |
| `opinionOffset` | int | Constant opinion modifier from this relation |
| `diedThought` | ThoughtDef | Thought when related pawn dies |
| `soldThought` | ThoughtDef | Thought when related pawn is sold |
| `romantic` | bool | Whether this is a romantic relationship |
| `familyByBloodRelation` | bool | Whether this is a blood family bond |

### PawnRelationWorker

```csharp
public class PawnRelationWorker_Mentor : PawnRelationWorker
{
    // Called during world generation to determine
    // if two pawns should have this relation
    public override float GenerationChance(
        Pawn generated, Pawn other,
        PawnGenerationRequest request)
    {
        // Return probability of relation forming at generation
        float ageDiff = other.ageTracker.AgeBiologicalYearsFloat
                      - generated.ageTracker.AgeBiologicalYearsFloat;
        if (ageDiff < 10f) return 0f;
        return 0.05f * Mathf.InverseLerp(10f, 30f, ageDiff);
    }

    // Create the relation between two pawns
    public override void CreateRelation(
        Pawn generated, Pawn other,
        ref PawnGenerationRequest request)
    {
        generated.relations.AddDirectRelation(
            MyRelationDefOf.Mentor, other);
    }
}
```

### Vanilla Relationship Types

**Non-Romantic:**

| Relation | Opinion Offset | Notes |
|----------|---------------|-------|
| Friend | +20 | Formed when opinion exceeds +80 |
| Rival | -25 | Formed when opinion drops below -80 |
| Acquaintance | 0 | Default non-stranger relation |

**Romantic:**

| Relation | Opinion Offset | Notes |
|----------|---------------|-------|
| Lover | +35 | Formed via successful romance attempt |
| Fiance | +45 | Formed via accepted marriage proposal |
| Spouse | +40 | Formed after marriage ceremony |
| Ex-lover | -15 | After breakup |
| Ex-spouse | -25 | After divorce |

**Family:**

| Relation | Opinion Offset |
|----------|---------------|
| Parent/Child | +20 |
| Sibling | +15 |
| Grandparent/Grandchild | +10 |
| Half-sibling | +10 |
| Uncle/Aunt / Nephew/Niece | +5 |
| Cousin | +5 |

### Manipulating Relations From Code

```csharp
// Add a direct relation
pawn.relations.AddDirectRelation(PawnRelationDefOf.Lover, otherPawn);

// Remove a direct relation
pawn.relations.RemoveDirectRelation(PawnRelationDefOf.Lover, otherPawn);

// Check if a relation exists
bool isLover = pawn.relations.DirectRelationExists(
    PawnRelationDefOf.Lover, otherPawn);

// Get all relations of a type
IEnumerable<DirectPawnRelation> lovers =
    pawn.relations.DirectRelationsOfDef(PawnRelationDefOf.Lover);

// Get opinion of another pawn
int opinion = pawn.relations.OpinionOf(otherPawn);

// Get all related pawns
IEnumerable<Pawn> relatedPawns = pawn.relations.RelatedPawns;

// Check compatibility (for romance)
float compat = pawn.relations.CompatibilityWith(otherPawn);

// Notify the relation tracker that something changed
pawn.relations.Notify_RescuedBy(rescuer);
```

## Opinion System

Opinions are numerical values (-100 to +100) that each pawn holds about other pawns. They are composed of constant modifiers (from relations, traits) and stacking memory thoughts.

### Opinion Calculation

```
Total Opinion = Base Relation Offset
              + Sum of all active ThoughtDef opinion offsets
              + Compatibility modifier
              + Beauty modifier (from Pretty/Ugly traits)
              + Pawn kind factor
```

### ThoughtDef (for Social Opinions)

Social thoughts are opinion modifiers tied to specific interactions or events.

```xml
<ThoughtDef>
  <defName>MyCustomSocialThought</defName>
  <thoughtClass>Thought_MemorySocial</thoughtClass>
  <durationDays>15</durationDays>
  <stackLimit>5</stackLimit>
  <stackedEffectMultiplier>0.75</stackedEffectMultiplier>
  <stages>
    <li>
      <label>was kind to me</label>
      <baseOpinionOffset>10</baseOpinionOffset>
    </li>
  </stages>
</ThoughtDef>
```

For social thoughts (opinion modifiers), use `Thought_MemorySocial` as the `thoughtClass` and `baseOpinionOffset` in stages instead of `baseMoodEffect`.

### Thought Types for Social

| Thought Class | Purpose |
|---------------|---------|
| `Thought_MemorySocial` | Time-limited opinion modifier about another pawn |
| `Thought_SituationalSocial` | Ongoing opinion modifier based on current conditions |
| `Thought_Defs` | Passive trait-based opinions (e.g., "Creepy breathing") |

### Social Fight Mechanics

When a negative interaction occurs, there is a chance of a social fight:

1. `socialFightBaseChance` from the InteractionDef is checked
2. Modified by the victim's aggressiveness trait
3. If triggered, both pawns drop what they are doing
4. They exchange melee attacks until one is downed
5. Both get "Social fight" memories affecting opinion and mood
6. A -15 "harmed me" opinion modifier is applied per hit landed

```csharp
// Trigger a social fight from code
pawn.interactions.StartSocialFight(otherPawn, "Custom reason");
```

## Mood System

### Need_Mood

`Need_Mood` is the central mood need that aggregates all active thoughts into a single mood level (0.0 to 1.0).

```
Mood Level = Sum of all thought mood effects
           + Baseline mood (trait-dependent, default ~0.5)
```

### ThoughtDef (for Mood)

```xml
<!-- Memory thought (decays over time) -->
<ThoughtDef>
  <defName>AteGoodMeal</defName>
  <thoughtClass>Thought_Memory</thoughtClass>
  <durationDays>1</durationDays>
  <stackLimit>1</stackLimit>
  <stages>
    <li>
      <label>ate a good meal</label>
      <description>That was a nice meal.</description>
      <baseMoodEffect>5</baseMoodEffect>
    </li>
  </stages>
</ThoughtDef>

<!-- Situational thought (active while condition is true) -->
<ThoughtDef>
  <defName>NeedShelter</defName>
  <thoughtClass>Thought_Situational</thoughtClass>
  <workerClass>ThoughtWorker_NeedShelter</workerClass>
  <stages>
    <li>
      <label>exposed to elements</label>
      <description>I have no roof over my head.</description>
      <baseMoodEffect>-5</baseMoodEffect>
    </li>
  </stages>
</ThoughtDef>
```

### ThoughtHandler

The `ThoughtHandler` on each pawn manages all active thoughts:

```csharp
// Add a memory thought
pawn.needs.mood.thoughts.memories.TryGainMemory(
    ThoughtDefOf.AteWithoutTable);

// Add a memory thought about another pawn (social)
pawn.needs.mood.thoughts.memories.TryGainMemory(
    MyThoughtDefOf.CustomSocialThought, otherPawn);

// Remove a specific thought
pawn.needs.mood.thoughts.memories.RemoveMemoriesOfDef(
    ThoughtDefOf.AteWithoutTable);

// Get all active thoughts
pawn.needs.mood.thoughts.GetAllMoodThoughts(outThoughts);

// Get current mood level
float mood = pawn.needs.mood.CurLevel; // 0.0 to 1.0
float moodPct = pawn.needs.mood.CurLevelPercentage;
```

### Custom ThoughtWorker

For situational thoughts that depend on dynamic conditions:

```csharp
public class ThoughtWorker_HasMyHediff : ThoughtWorker
{
    protected override ThoughtState CurrentStateInternal(Pawn p)
    {
        if (p.health.hediffSet.HasHediff(MyHediffDefOf.MyCondition))
        {
            // Return the stage index (0-based)
            float severity = p.health.hediffSet
                .GetFirstHediffOfDef(MyHediffDefOf.MyCondition).Severity;
            if (severity > 0.8f)
                return ThoughtState.ActiveAtStage(2); // Worst stage
            if (severity > 0.4f)
                return ThoughtState.ActiveAtStage(1);
            return ThoughtState.ActiveAtStage(0);
        }
        return ThoughtState.Inactive;
    }
}
```

## Ideology Integration Points

With the Ideology DLC, the social system gains additional layers.

### Precepts Affecting Social

| Precept Type | Social Impact |
|-------------|---------------|
| Role assignments | Opinion bonuses for role holders |
| Apparel requirements | Opinion modifiers for desired/despised apparel |
| Ritual participation | Social bonuses from shared rituals |
| Conversion | Interactions for ideology conversion attempts |
| Guilty/Innocent | Opinion based on ideology violation |

### Ideo-Related Social Code

```csharp
// Check ideo compatibility
bool sameIdeo = pawn.Ideo == otherPawn.Ideo;

// Get ideo opinion modifiers
float ideoOpinion = pawn.ideo?.IdeoOpinionOf(otherPawn) ?? 0f;

// Check precept
if (pawn.Ideo?.HasPrecept(MyPreceptDefOf.CustomPrecept) == true)
{
    // Modify interaction weight
}

// Conversion attempt
if (pawn.ideo?.Ideo != otherPawn.ideo?.Ideo)
{
    // InteractionDefOf.Convert handles conversion attempts
    float certaintyImpact = pawn.GetStatValue(StatDefOf.ConversionPower);
}
```

## Social Skill Effects

The Social skill affects many parts of the social system:

| Effect | Scaling |
|--------|---------|
| Trade price improvement | Higher Social = better prices |
| Interaction frequency | Higher Social = more interactions initiated |
| Romance success chance | Modified by Social skill |
| Conversion power | Higher Social = more effective conversion |
| Arrest success chance | Modified by Social skill |
| Recruitment chance | Higher Social = faster recruitment |
| Social impact stat | Scales opinion changes from interactions |
| Taming chance | Partially modified by social factors |

### Social Impact Stat

The `SocialImpact` stat scales how much weight a pawn's social interactions carry:

```csharp
float socialImpact = pawn.GetStatValue(StatDefOf.SocialImpact);
// Modifiers include:
// - Social skill level
// - Talking/Hearing capacity
// - Apparel with social impact bonifiers
// - Traits (e.g., Beautiful, Ugly)
```

## Practical Examples for Mod Development

### Adding a Custom Interaction

```xml
<!-- InteractionDef -->
<InteractionDef>
  <defName>ShareStory</defName>
  <label>share story</label>
  <workerClass>MyMod.InteractionWorker_ShareStory</workerClass>
  <interactionMote>Mote_Speech</interactionMote>
  <socialFightBaseChance>0</socialFightBaseChance>
  <recipientThought>HeardGoodStory</recipientThought>
  <initiatorXpGainSkill>Social</initiatorXpGainSkill>
  <initiatorXpGainAmount>8</initiatorXpGainAmount>
  <symbol>sharestory</symbol>
  <logRulesInitiator>
    <rulesStrings>
      <li>r_logentry->[INITIATOR_nameDef] told [RECIPIENT_nameDef] an interesting story</li>
    </rulesStrings>
  </logRulesInitiator>
</InteractionDef>

<!-- Associated ThoughtDef -->
<ThoughtDef>
  <defName>HeardGoodStory</defName>
  <thoughtClass>Thought_MemorySocial</thoughtClass>
  <durationDays>3</durationDays>
  <stackLimit>3</stackLimit>
  <stackedEffectMultiplier>0.5</stackedEffectMultiplier>
  <stages>
    <li>
      <label>told me a good story</label>
      <baseOpinionOffset>8</baseOpinionOffset>
    </li>
  </stages>
</ThoughtDef>
```

### Triggering an Interaction From Code

```csharp
// Force an interaction between two pawns
InteractionDef myInteraction = DefDatabase<InteractionDef>.GetNamed("ShareStory");
initiator.interactions.TryInteractWith(recipient, myInteraction);

// Check if interaction is possible
bool canInteract = initiator.interactions.CanInteractNowWith(
    recipient, myInteraction);
```
