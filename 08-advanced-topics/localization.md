# Localization

This guide covers the localization system in RimWorld modding, including folder structure, keyed translations, DefInjected translations, string formatting, the grammar resolver, and best practices for supporting multiple languages.

## Language Folder Structure

Languages are organized in a `Languages/` directory at the mod root. Each language has its own subfolder containing translation files.

```
MyMod/
  Languages/
    English/
      Keyed/
        MyMod_Keys.xml
      DefInjected/
        ThingDef/
          Items.xml
        HediffDef/
          Hediffs.xml
      Strings/
        WordLists/
          Adjectives.txt
    Korean/
      Keyed/
        MyMod_Keys.xml
      DefInjected/
        ThingDef/
          Items.xml
    Japanese/
      Keyed/
        MyMod_Keys.xml
    ChineseSimplified/
      Keyed/
        MyMod_Keys.xml
```

### Language Subfolder Contents

| Subfolder | Purpose |
|---|---|
| `Keyed/` | Key-value string translations for use in C# code |
| `DefInjected/` | Translations for Def XML fields (labels, descriptions) |
| `Strings/` | Word lists for procedural text generation (RulePackDef) |

### Supported Language Folder Names

RimWorld recognizes these language folder names:

```
English, French, German, Spanish, Portuguese,
PortugueseBrazilian, Polish, Russian, Japanese,
Korean, ChineseSimplified, ChineseTraditional,
Czech, Danish, Dutch, Estonian, Finnish, Hungarian,
Italian, Norwegian, Romanian, Slovak, Swedish,
Turkish, Ukrainian
```

## Keyed Translations

Keyed translations define string keys that are looked up from C# code. These are the primary way to make UI text translatable.

### Defining Keys

File names and subfolder structure within `Keyed/` do not matter -- only the key names matter. Organize files however is convenient.

```xml
<!-- Languages/English/Keyed/MyMod_Settings.xml -->
<?xml version="1.0" encoding="utf-8"?>
<LanguageData>
    <!-- Basic key-value pairs -->
    <MyMod_SettingsTitle>My Mod Settings</MyMod_SettingsTitle>
    <MyMod_EnableFeature>Enable feature</MyMod_EnableFeature>
    <MyMod_EnableFeatureDesc>Toggles the main feature on or off.</MyMod_EnableFeatureDesc>

    <!-- Keys with format placeholders -->
    <MyMod_PawnStatus>{0} is currently {1}.</MyMod_PawnStatus>
    <MyMod_CountDisplay>Found {0} items out of {1} total.</MyMod_CountDisplay>

    <!-- Named arguments (RimWorld convention) -->
    <MyMod_InteractionLog>{INITIATOR_nameDef} talked with {RECIPIENT_nameDef}.</MyMod_InteractionLog>
</LanguageData>
```

### Creating Translations

```xml
<!-- Languages/Korean/Keyed/MyMod_Settings.xml -->
<?xml version="1.0" encoding="utf-8"?>
<LanguageData>
    <MyMod_SettingsTitle>내 모드 설정</MyMod_SettingsTitle>
    <MyMod_EnableFeature>기능 활성화</MyMod_EnableFeature>
    <MyMod_EnableFeatureDesc>메인 기능을 켜거나 끕니다.</MyMod_EnableFeatureDesc>
    <MyMod_PawnStatus>{0}은(는) 현재 {1} 상태입니다.</MyMod_PawnStatus>
    <MyMod_CountDisplay>{1}개 중 {0}개의 아이템을 찾았습니다.</MyMod_CountDisplay>
</LanguageData>
```

**Important:** You must create Keyed files for your default language (English) as well. Unlike DefInjected, keyed strings have no "source" in the Defs -- they exist only in language files.

## Using Translations in C# Code

### The Translate() Pattern

```csharp
using Verse;

public class MySettingsUI
{
    public void DrawSettings(Rect rect)
    {
        // Basic translation lookup
        string title = "MyMod_SettingsTitle".Translate();

        // Translation with format arguments
        string status = "MyMod_PawnStatus".Translate(pawn.Name, stateLabel);

        // Translation with multiple arguments
        string count = "MyMod_CountDisplay".Translate(found, total);

        // Using TaggedString for rich text support
        TaggedString description = "MyMod_EnableFeatureDesc".Translate();

        // Check if a key exists before translating
        if ("MyMod_OptionalKey".CanTranslate())
        {
            string optional = "MyMod_OptionalKey".Translate();
        }
    }
}
```

### TranslatorFormattedStringExtensions

The `.Translate()` extension method returns a `TaggedString`, which supports formatting and named arguments:

```csharp
// Positional arguments -- {0}, {1}, etc.
"MyMod_Message".Translate(arg0, arg1);

// Named arguments via NamedArgument
"MyMod_PawnAction".Translate(
    pawn.Named("PAWN"),
    target.Named("TARGET")
);
```

### TaggedString vs string

`.Translate()` returns `TaggedString`, not `string`. `TaggedString` implicitly converts to `string` but preserves tag information for the grammar resolver:

```csharp
// Both work due to implicit conversion
string s = "MyKey".Translate();
TaggedString ts = "MyKey".Translate();

// TaggedString supports string operations
TaggedString combined = "MyMod_Part1".Translate() + " " + "MyMod_Part2".Translate();

// Colorize with tags
TaggedString colored = "MyMod_Warning".Translate().Colorize(Color.red);
```

## DefInjected Translations

DefInjected translations override text fields in XML Defs. They translate labels, descriptions, and other user-facing strings defined in Defs.

### Folder Structure

The folder structure within `DefInjected/` must mirror the Def type hierarchy:

```
Languages/
  English/
    DefInjected/
      ThingDef/
        Items_MyMod.xml        -- translates ThingDef fields
      HediffDef/
        Hediffs_MyMod.xml      -- translates HediffDef fields
      ThoughtDef/
        Thoughts_MyMod.xml     -- translates ThoughtDef fields
      RecipeDef/
        Recipes_MyMod.xml
      JobDef/
        Jobs_MyMod.xml
```

### Translation File Format

```xml
<!-- Languages/Korean/DefInjected/ThingDef/Items_MyMod.xml -->
<?xml version="1.0" encoding="utf-8"?>
<LanguageData>
    <!-- Format: <DefName.fieldName>Translation</DefName.fieldName> -->
    <MyMod_VocalLinkCatalyst.label>보컬 링크 촉매제</MyMod_VocalLinkCatalyst.label>
    <MyMod_VocalLinkCatalyst.description>뇌에 이식하면 LLM 기반 대화 기능이 활성화됩니다.</MyMod_VocalLinkCatalyst.description>

    <!-- Nested fields use dot notation -->
    <MyMod_VocalLinkCatalyst.ingestible.ingestCommandString>이식</MyMod_VocalLinkCatalyst.ingestible.ingestCommandString>

    <!-- List items use index -->
    <MyMod_VocalLinkCatalyst.comps.0.compClass>CompProperties_UseEffect</MyMod_VocalLinkCatalyst.comps.0.compClass>
</LanguageData>
```

### Translating Hediff and Thought Defs

```xml
<!-- Languages/Korean/DefInjected/HediffDef/Hediffs_MyMod.xml -->
<LanguageData>
    <RimTalk_VocalLinkImplant.label>보컬 링크 임플란트</RimTalk_VocalLinkImplant.label>
    <RimTalk_VocalLinkImplant.description>이 임플란트는 AI 기반 대화 생성을 가능하게 합니다.</RimTalk_VocalLinkImplant.description>

    <!-- Stages in hediffs with severity stages -->
    <RimTalk_VocalLinkImplant.stages.0.label>활성</RimTalk_VocalLinkImplant.stages.0.label>
</LanguageData>

<!-- Languages/Korean/DefInjected/ThoughtDef/Thoughts_MyMod.xml -->
<LanguageData>
    <RimTalk_Chitchat.stages.0.label>즐거운 수다</RimTalk_Chitchat.stages.0.label>
    <RimTalk_Chitchat.stages.0.description>{PAWN_nameDef}이(가) 즐거운 대화를 나눴습니다.</RimTalk_Chitchat.stages.0.description>
</LanguageData>
```

## String Formatting and Tagged Strings

### Named Arguments in Translations

RimWorld uses a named argument system with curly braces:

```xml
<!-- In Keyed translation -->
<MyMod_EventLog>{PAWN_nameDef} has completed the ritual at {LOCATION}.</MyMod_EventLog>
```

```csharp
// Supply named arguments in C#
string log = "MyMod_EventLog".Translate(
    pawn.Named("PAWN"),
    location.Named("LOCATION")
);
```

### Standard Named Argument Properties

When you pass a `Pawn` as a named argument, these properties are available in the template:

| Property | Example | Result |
|---|---|---|
| `{PAWN_nameDef}` | Pawn name (short) | "Riley" |
| `{PAWN_nameFull}` | Pawn full name | "Riley 'Thunder' Johnson" |
| `{PAWN_pronoun}` | Subject pronoun | "he"/"she"/"they" |
| `{PAWN_possessive}` | Possessive pronoun | "his"/"her"/"their" |
| `{PAWN_objective}` | Object pronoun | "him"/"her"/"them" |
| `{PAWN_kind}` | Kind label | "colonist" |
| `{PAWN_title}` | Title | "knight" |

### Colorized and Formatted Strings

```csharp
// Colorize text
TaggedString warning = "MyMod_Warning".Translate().Colorize(ColorLibrary.Red);

// Bold (using Unity rich text tags)
string bold = "<b>" + "MyMod_Title".Translate() + "</b>";

// Resolve all tags to plain string
string resolved = "MyMod_Message".Translate().Resolve();
```

## Grammar Resolver and RulePackDef

### How the Grammar Resolver Works

RimWorld's `GrammarResolver` generates text from rule-based grammars. It is used for backstory descriptions, interaction logs, incident descriptions, and procedural name generation.

Symbols are enclosed in curly braces `{}` and consist of two parts separated by an underscore: the symbol name and its property.

### Defining a RulePackDef

```xml
<RulePackDef>
    <defName>MyMod_InteractionRules</defName>
    <rulePack>
        <rulesStrings>
            <!-- Root rule: entry point for text generation -->
            <li>r_logentry->[INITIATOR_nameDef] [action] [RECIPIENT_nameDef].</li>

            <!-- Action variants: grammar resolver picks randomly -->
            <li>action->chatted with</li>
            <li>action->shared stories with</li>
            <li>action->debated philosophy with</li>
            <li>action->told a joke to</li>
        </rulesStrings>
    </rulePack>
</RulePackDef>
```

### Using GrammarRequest in C# Code

```csharp
using Verse.Grammar;

public string GenerateInteractionText(Pawn initiator, Pawn recipient)
{
    GrammarRequest request = default;

    // Add pawn rules
    request.Rules.AddRange(GrammarUtility.RulesForPawn(
        "INITIATOR", initiator, request.Constants));
    request.Rules.AddRange(GrammarUtility.RulesForPawn(
        "RECIPIENT", recipient, request.Constants));

    // Add custom rules
    request.Rules.Add(new Rule_String("topic", "the weather"));
    request.Rules.Add(new Rule_String("topic", "colony politics"));
    request.Rules.Add(new Rule_String("topic", "their favorite meals"));

    // Include a RulePackDef
    request.Includes.Add(MyDefOf.MyMod_InteractionRules);

    // Resolve the grammar
    string result = GrammarResolver.Resolve("r_logentry", request);
    return result; // e.g., "Riley chatted with Morgan about the weather."
}
```

### Translating RulePackDefs

```xml
<!-- Languages/Korean/DefInjected/RulePackDef/Interactions_MyMod.xml -->
<LanguageData>
    <MyMod_InteractionRules.rulesStrings.0>[INITIATOR_nameDef]이(가) [RECIPIENT_nameDef]와(과) [action].</MyMod_InteractionRules.rulesStrings.0>
    <MyMod_InteractionRules.rulesStrings.1>수다를 떨었습니다</MyMod_InteractionRules.rulesStrings.1>
    <MyMod_InteractionRules.rulesStrings.2>이야기를 나눴습니다</MyMod_InteractionRules.rulesStrings.2>
</LanguageData>
```

## Plural Forms

### English Plural Handling

RimWorld handles basic English plurals through the grammar resolver:

```xml
<!-- Use _labelPlural for custom plurals in ThingDefs -->
<ThingDef>
    <defName>MyMod_SpecialItem</defName>
    <label>magic crystal</label>
    <!-- RimWorld auto-generates "magic crystals" for most cases -->
    <!-- Override when auto-generation fails: -->
    <!-- <labelPlural>magic crystals</labelPlural> -->
</ThingDef>
```

### Quantity-Dependent Text

```xml
<!-- Use {X_count} for quantity-aware text -->
<MyMod_ItemCount>{0} {1_labelPlural} found.</MyMod_ItemCount>
```

```csharp
// Generates "5 magic crystals found." or "1 magic crystal found."
string text = "MyMod_ItemCount".Translate(count, thingDef);
```

### Language-Specific Grammar

Some languages have complex grammar rules (gender, case, etc.). RimWorld supports these through language-specific `LanguageWorker` classes. When adding a new language, you do not need to write a LanguageWorker -- RimWorld provides them for all supported languages.

## Strings Directory (Word Lists)

The `Strings/` subfolder contains plain text files used by `RulePackDef` for word lists:

```
Languages/
  English/
    Strings/
      Names/
        MyMod_Names.txt
      Adjectives/
        MyMod_Adjectives.txt
```

```
# MyMod_Names.txt -- one entry per line
Alpha
Beta
Gamma
Delta
Epsilon
```

Reference in a RulePackDef:

```xml
<RulePackDef>
    <defName>MyMod_NameGenerator</defName>
    <rulePack>
        <rulesFiles>
            <li>Names/MyMod_Names->name</li>
        </rulesFiles>
        <rulesStrings>
            <li>r_name->Project [name]</li>
            <li>r_name->Operation [name]</li>
        </rulesStrings>
    </rulePack>
</RulePackDef>
```

## Adding Language Support to Your Mod

### Step-by-Step Process

1. **Create English base files** -- always start with English as the source language

2. **Create Keyed files** for all UI strings:
   ```xml
   <!-- Languages/English/Keyed/MyMod_Keys.xml -->
   <LanguageData>
       <MyMod_Key1>English text</MyMod_Key1>
   </LanguageData>
   ```

3. **Create DefInjected files** for Def translations (optional for English if Defs already have English text)

4. **Copy the English folder** to create new language folders:
   ```
   cp -r Languages/English Languages/Korean
   ```

5. **Translate all values** in the copied files, keeping keys identical

6. **Test** by changing the game language in Options

### Translation Helper Tools

- **Mod Translation Tool** (by Kkokoros) -- helps identify untranslated keys
- **Auto Translation** -- provides machine translation as a starting point
- Community translation guides provide checklists for common fields

### Best Practices

1. **Use descriptive key names** -- `MyMod_Settings_ApiKey_Tooltip` over `MyMod_Text23`
2. **Keep format arguments consistent** -- do not change the order of `{0}`, `{1}` between languages without good reason
3. **Test with long languages** -- German text is typically 30% longer than English; check for UI overflow
4. **Provide context comments** -- help translators understand where text appears
5. **Use `CanTranslate()` for optional keys** -- gracefully handle missing translations
6. **Include translator credits** -- add a comment or credit file in language folders
7. **Tag argument names meaningfully** -- `{PAWN_nameDef}` is self-documenting; `{0}` is not

### Common Mistakes

```csharp
// BAD: hardcoded English string
Messages.Message("Operation complete!", MessageTypeDefOf.NeutralEvent);

// GOOD: translatable key
Messages.Message("MyMod_OperationComplete".Translate(), MessageTypeDefOf.NeutralEvent);

// BAD: string concatenation that breaks translation
string msg = "Found " + count + " items";

// GOOD: use format arguments
string msg = "MyMod_FoundItems".Translate(count);
// Key: <MyMod_FoundItems>{0}개의 아이템을 찾았습니다.</MyMod_FoundItems>
// Translators can reorder arguments freely
```

## Example: Full Localization Setup

Here is a complete example showing all localization components:

### Def with Translatable Fields

```xml
<!-- Defs/ThingDefs/MyMod_Items.xml -->
<ThingDef>
    <defName>MyMod_Analyzer</defName>
    <label>neural analyzer</label>
    <description>A device that analyzes neural patterns for AI training.</description>
</ThingDef>
```

### Keyed Translations

```xml
<!-- Languages/English/Keyed/MyMod_UI.xml -->
<LanguageData>
    <MyMod_AnalyzeButton>Analyze</MyMod_AnalyzeButton>
    <MyMod_AnalyzeDesc>Run neural analysis on {PAWN_nameDef}.</MyMod_AnalyzeDesc>
    <MyMod_AnalysisComplete>Analysis of {PAWN_nameDef} complete. Found {0} patterns.</MyMod_AnalysisComplete>
</LanguageData>
```

### DefInjected for Korean

```xml
<!-- Languages/Korean/DefInjected/ThingDef/MyMod_Items.xml -->
<LanguageData>
    <MyMod_Analyzer.label>신경 분석기</MyMod_Analyzer.label>
    <MyMod_Analyzer.description>AI 학습을 위한 신경 패턴 분석 장치입니다.</MyMod_Analyzer.description>
</LanguageData>

<!-- Languages/Korean/Keyed/MyMod_UI.xml -->
<LanguageData>
    <MyMod_AnalyzeButton>분석</MyMod_AnalyzeButton>
    <MyMod_AnalyzeDesc>{PAWN_nameDef}에 대한 신경 분석을 실행합니다.</MyMod_AnalyzeDesc>
    <MyMod_AnalysisComplete>{PAWN_nameDef}의 분석이 완료되었습니다. {0}개의 패턴을 발견했습니다.</MyMod_AnalysisComplete>
</LanguageData>
```

### C# Usage

```csharp
public class AnalyzerUI
{
    public void Draw(Rect rect, Pawn pawn)
    {
        // Button with translated label
        if (Widgets.ButtonText(rect, "MyMod_AnalyzeButton".Translate()))
        {
            // Translated tooltip with named pawn argument
            string desc = "MyMod_AnalyzeDesc".Translate(pawn.Named("PAWN"));

            // After analysis -- translated result with positional args
            int patternCount = RunAnalysis(pawn);
            Messages.Message(
                "MyMod_AnalysisComplete".Translate(pawn.Named("PAWN"), patternCount),
                MessageTypeDefOf.NeutralEvent
            );
        }
    }
}
```
