# XML Modding

RimWorld's content is defined through XML definitions (Defs). XML modding covers two areas: creating new Defs and patching existing ones.

## Def Files

All def files live under `Defs/` (or a version-specific equivalent via LoadFolders). RimWorld recursively loads every `.xml` file in the directory. Subfolder organization is for human readability only.

### Basic Def Structure

```xml
<?xml version="1.0" encoding="utf-8"?>
<Defs>
  <ThingDef>
    <defName>MyWidget</defName>
    <label>my widget</label>
    <description>A useful widget.</description>
    <!-- ... fields ... -->
  </ThingDef>

  <ThingDef>
    <defName>AnotherWidget</defName>
    <!-- ... -->
  </ThingDef>
</Defs>
```

- The root element is always `<Defs>`.
- Each child element names the Def type (e.g., `ThingDef`, `RecipeDef`, `HediffDef`).
- `defName` is the unique identifier within its Def type.
- `label` is the lowercase display name shown to players.
- Multiple Defs of different types can coexist in one file.

---

## Def Inheritance

RimWorld implements XML inheritance using `Name`, `ParentName`, and `Abstract` attributes. This follows the DRY principle to avoid repeating common field values.

### Name and ParentName

```xml
<!-- Base definition (can be abstract or concrete) -->
<ThingDef Name="BaseGun" ParentName="BaseWeapon">
  <techLevel>Industrial</techLevel>
  <weaponTags>
    <li>Gun</li>
  </weaponTags>
  <!-- inherited: everything from BaseWeapon -->
</ThingDef>

<!-- Concrete child inheriting from BaseGun -->
<ThingDef ParentName="BaseGun">
  <defName>Gun_Revolver</defName>
  <label>revolver</label>
  <description>An ancient pattern single-action revolver.</description>
  <statBases>
    <MarketValue>160</MarketValue>
  </statBases>
</ThingDef>
```

### Abstract Defs

Defs marked `Abstract="True"` serve only as inheritance bases. They are never instantiated in-game and do not require a `defName`.

```xml
<ThingDef Name="BaseMeleeWeapon" Abstract="True">
  <thingClass>ThingWithComps</thingClass>
  <category>Item</category>
  <useHitPoints>true</useHitPoints>
  <selectable>true</selectable>
  <pathCost>14</pathCost>
  <drawGUIOverlay>true</drawGUIOverlay>
  <statBases>
    <MaxHitPoints>100</MaxHitPoints>
    <Flammability>1.0</Flammability>
  </statBases>
</ThingDef>
```

### Inheritance Chains

Vanilla RimWorld uses deep inheritance chains:

```
BaseThingBuildable          (Abstract)
  -> BaseBuildable          (Abstract)
    -> BaseWeapon           (Abstract)
      -> BaseGun            (Abstract)
        -> BaseMakeableGun  (Abstract)
          -> Gun_Revolver   (concrete, has defName)
```

### Inheritance Rules

1. **Single-value fields**: Child overrides parent completely.
2. **List fields**: Child **appends** to parent's list (does not replace).
3. **Abstract Defs** are never generated. Use them only as bases.
4. **Inherit as deep as possible**: Find the vanilla abstract closest to what you need and inherit from it.
5. **Never duplicate vanilla abstracts** in your mod -- inherit from them.
6. **Use unique Name attributes** (prefix with your mod name) to avoid collisions.

### Clearing Inherited Lists

If you need to replace rather than append to an inherited list, use the `Inherit="False"` attribute:

```xml
<ThingDef ParentName="BaseGun">
  <defName>Gun_Custom</defName>
  <!-- Replace the inherited list instead of appending -->
  <weaponTags Inherit="False">
    <li>CustomTag</li>
  </weaponTags>
</ThingDef>
```

---

## Patch Files

Patch files live in `Patches/` (or version-specific equivalent). They modify Defs from Core or other mods after all Defs are loaded but before the database is built.

### File Structure

```xml
<?xml version="1.0" encoding="utf-8"?>
<Patch>
  <Operation Class="PatchOperationAdd">
    <!-- ... -->
  </Operation>
  <Operation Class="PatchOperationReplace">
    <!-- ... -->
  </Operation>
</Patch>
```

The root element is `<Patch>`. Each `<Operation>` specifies a `Class` attribute naming the PatchOperation type.

---

## XPath Syntax

Most PatchOperations target nodes using XPath. RimWorld uses a single master XML document containing all Defs from all mods.

### Basic Selectors

```xpath
<!-- Select a ThingDef by defName -->
Defs/ThingDef[defName="Apparel_Parka"]

<!-- Select any Def type by defName (wildcard parent) -->
*/ThingDef[defName="Apparel_Parka"]

<!-- Select a specific field -->
Defs/ThingDef[defName="Apparel_Parka"]/statBases/MarketValue

<!-- Select abstract Defs by Name attribute -->
Defs/ThingDef[@Name="ApparelMakeableBase"]
```

### Useful XPath Expressions

```xpath
<!-- Multiple conditions with 'or' -->
*/ThingDef[defName="Parka" or defName="Jacket" or defName="Duster"]

<!-- Multiple conditions with 'and' -->
*/ThingDef[defName="Parka" and @ParentName="ApparelBase"]

<!-- Text content matching -->
*/ThingDef/weaponTags/li[text()="Gun"]

<!-- Contains function -->
*/ThingDef[contains(defName, "Gun_")]

<!-- Position: select first/last list item -->
*/ThingDef[defName="Parka"]/apparel/layers/li[1]
*/ThingDef[defName="Parka"]/apparel/layers/li[last()]

<!-- Descendant search (slower, use sparingly) -->
//ThingDef[defName="Parka"]
```

### XPath Axis Examples

```xpath
<!-- Children of a specific node -->
*/ThingDef[defName="Parka"]/statBases/*

<!-- Following siblings -->
*/ThingDef[defName="Parka"]/following-sibling::ThingDef

<!-- Parent node -->
*/ThingDef[defName="Parka"]/statBases/MarketValue/..
```

---

## PatchOperation Types

### PatchOperationAdd

Adds child node(s) to the selected node.

```xml
<!-- Add a stat to an existing statBases -->
<Operation Class="PatchOperationAdd">
  <xpath>Defs/ThingDef[defName="Apparel_Parka"]/statBases</xpath>
  <value>
    <ArmorRating_Blunt>0.10</ArmorRating_Blunt>
  </value>
</Operation>

<!-- Add a comp to a ThingDef -->
<Operation Class="PatchOperationAdd">
  <xpath>Defs/ThingDef[defName="Apparel_Parka"]/comps</xpath>
  <value>
    <li Class="CompProperties_Glower">
      <glowRadius>5</glowRadius>
      <glowColor>(0,255,0,0)</glowColor>
    </li>
  </value>
</Operation>
```

**Order attribute**: Control where in the children the new node appears:

```xml
<Operation Class="PatchOperationAdd">
  <xpath>Defs/ThingDef[defName="Parka"]/comps</xpath>
  <value>
    <li>...</li>
  </value>
  <order>Prepend</order> <!-- Prepend or Append (default) -->
</Operation>
```

### PatchOperationInsert

Inserts sibling node(s) next to the selected node (not as children).

```xml
<!-- Insert a new field after statBases -->
<Operation Class="PatchOperationInsert">
  <xpath>Defs/ThingDef[defName="Parka"]/statBases</xpath>
  <value>
    <equippedStatOffsets>
      <MoveSpeed>0.5</MoveSpeed>
    </equippedStatOffsets>
  </value>
</Operation>
```

### PatchOperationRemove

Removes the selected node(s).

```xml
<!-- Remove a stat -->
<Operation Class="PatchOperationRemove">
  <xpath>Defs/ThingDef[defName="Parka"]/statBases/Insulation_Cold</xpath>
</Operation>

<!-- Remove an entire ThingDef -->
<Operation Class="PatchOperationRemove">
  <xpath>Defs/ThingDef[defName="Parka"]</xpath>
</Operation>
```

### PatchOperationReplace

Replaces the selected node(s) with new content.

```xml
<!-- Change a stat value -->
<Operation Class="PatchOperationReplace">
  <xpath>Defs/ThingDef[defName="Parka"]/statBases/MarketValue</xpath>
  <value>
    <MarketValue>500</MarketValue>
  </value>
</Operation>

<!-- Replace an entire list -->
<Operation Class="PatchOperationReplace">
  <xpath>Defs/ThingDef[defName="Parka"]/apparel/layers</xpath>
  <value>
    <layers>
      <li>OnSkin</li>
      <li>Shell</li>
    </layers>
  </value>
</Operation>
```

### PatchOperationAttributeSet

Adds or overwrites an XML attribute on the selected element.

```xml
<Operation Class="PatchOperationAttributeSet">
  <xpath>Defs/ThingDef[defName="Parka"]/comps/li[@Class="CompProperties_Drug"]</xpath>
  <attribute>Class</attribute>
  <value>MyMod.CompProperties_CustomDrug</value>
</Operation>
```

### PatchOperationAttributeAdd

Adds an attribute only if it does not already exist.

```xml
<Operation Class="PatchOperationAttributeAdd">
  <xpath>Defs/ThingDef[defName="Parka"]</xpath>
  <attribute>MayRequire</attribute>
  <value>mymod.packageid</value>
</Operation>
```

### PatchOperationAttributeRemove

Removes an attribute from the selected element.

```xml
<Operation Class="PatchOperationAttributeRemove">
  <xpath>Defs/ThingDef[defName="Parka"]/comps/li[@Class="CompProperties_Drug"]</xpath>
  <attribute>Class</attribute>
</Operation>
```

### PatchOperationAddModExtension

Adds a `ModExtension` to a Def. Requires a corresponding C# class inheriting from `DefModExtension`.

```xml
<Operation Class="PatchOperationAddModExtension">
  <xpath>Defs/ThingDef[defName="Parka"]</xpath>
  <value>
    <li Class="MyMod.MyModExtension">
      <customField>42</customField>
    </li>
  </value>
</Operation>
```

### PatchOperationSetName

Renames the XML tag of the selected node.

```xml
<!-- Rename a tag -->
<Operation Class="PatchOperationSetName">
  <xpath>Defs/ThingDef[defName="Parka"]/statBases/MarketValue</xpath>
  <name>MaxMarketValue</name>
</Operation>
```

---

## Conditional and Composite Operations

### PatchOperationTest

Tests whether an XPath matches any nodes. Does not modify anything. Used inside `PatchOperationSequence` for conditional logic.

```xml
<li Class="PatchOperationTest">
  <xpath>Defs/ThingDef[defName="Parka"]/costList</xpath>
</li>
```

The `success` attribute controls inversion:

```xml
<!-- Succeeds when the node does NOT exist -->
<li Class="PatchOperationTest">
  <xpath>Defs/ThingDef[defName="Parka"]/costList</xpath>
  <success>Invert</success>
</li>
```

### PatchOperationSequence

Executes a list of operations in order. By default, aborts on the first failure.

```xml
<Operation Class="PatchOperationSequence">
  <success>Always</success>
  <operations>
    <!-- Test if costList does NOT exist -->
    <li Class="PatchOperationTest">
      <xpath>Defs/ThingDef[defName="Parka"]/costList</xpath>
      <success>Invert</success>
    </li>
    <!-- If test passed (no costList), add one -->
    <li Class="PatchOperationAdd">
      <xpath>Defs/ThingDef[defName="Parka"]</xpath>
      <value>
        <costList>
          <Cloth>40</Cloth>
        </costList>
      </value>
    </li>
  </operations>
</Operation>
```

**Success modes**:
- *(default)* -- Sequence succeeds if all operations succeed; aborts on first failure.
- `Always` -- Sequence always reports success regardless of individual operation results.
- `Invert` -- Inverts the overall result.

### PatchOperationConditional

Tests an XPath and branches based on the result.

```xml
<Operation Class="PatchOperationConditional">
  <xpath>Defs/ThingDef[defName="Parka"]/costList</xpath>
  <!-- Runs if the xpath matches -->
  <match Class="PatchOperationReplace">
    <xpath>Defs/ThingDef[defName="Parka"]/costList</xpath>
    <value>
      <costList>
        <Cloth>100</Cloth>
      </costList>
    </value>
  </match>
  <!-- Runs if the xpath does NOT match -->
  <nomatch Class="PatchOperationAdd">
    <xpath>Defs/ThingDef[defName="Parka"]</xpath>
    <value>
      <costList>
        <Cloth>100</Cloth>
      </costList>
    </value>
  </nomatch>
</Operation>
```

### PatchOperationFindMod

Branches based on whether another mod is loaded (checks by display name, not package ID).

```xml
<Operation Class="PatchOperationFindMod">
  <mods>
    <li>Combat Extended</li>
  </mods>
  <!-- Runs when Combat Extended is active -->
  <match Class="PatchOperationAdd">
    <xpath>Defs/ThingDef[defName="MyGun"]/comps</xpath>
    <value>
      <li Class="CombatExtended.CompProperties_AmmoUser">
        <magazineSize>30</magazineSize>
      </li>
    </value>
  </match>
  <!-- Runs when Combat Extended is NOT active (optional) -->
  <nomatch Class="PatchOperationSequence">
    <operations>
      <!-- vanilla-compatible patches -->
    </operations>
  </nomatch>
</Operation>
```

The `<mods>` list acts as OR -- any match triggers `<match>`.

---

## MayRequire Attribute

For individual XML elements that should only load when a specific mod/DLC is active:

```xml
<ThoughtDef>
  <defName>MyThought</defName>
  <stages>
    <li>
      <label>happy</label>
      <baseMoodEffect>5</baseMoodEffect>
    </li>
  </stages>
  <nullifyingHediffs>
    <!-- Only applies if Anomaly DLC is active -->
    <li MayRequire="Ludeon.RimWorld.Anomaly">Inhumanized</li>
  </nullifyingHediffs>
</ThoughtDef>
```

`MayRequire` takes a package ID and gracefully ignores the element if the mod is not loaded. This is cleaner than using PatchOperationFindMod for simple conditional elements.

---

## Common XML Patterns

### Custom Item (ThingDef)

```xml
<ThingDef ParentName="ResourceBase">
  <defName>MyMod_CustomOre</defName>
  <label>custom ore</label>
  <description>A rare mineral with unusual properties.</description>
  <graphicData>
    <texPath>MyMod/Items/CustomOre</texPath>
    <graphicClass>Graphic_StackCount</graphicClass>
  </graphicData>
  <thingClass>ThingWithComps</thingClass>
  <useHitPoints>true</useHitPoints>
  <statBases>
    <MaxHitPoints>50</MaxHitPoints>
    <MarketValue>25</MarketValue>
    <Mass>0.5</Mass>
    <Flammability>0</Flammability>
  </statBases>
  <stackLimit>75</stackLimit>
  <thingCategories>
    <li>ResourcesRaw</li>
  </thingCategories>
</ThingDef>
```

### Custom Building (ThingDef)

```xml
<ThingDef ParentName="BuildingBase">
  <defName>MyMod_CustomBench</defName>
  <label>custom workbench</label>
  <description>A specialized workbench.</description>
  <thingClass>Building_WorkTable</thingClass>
  <graphicData>
    <texPath>MyMod/Buildings/CustomBench</texPath>
    <graphicClass>Graphic_Multi</graphicClass>
    <drawSize>(3,1)</drawSize>
  </graphicData>
  <size>(3,1)</size>
  <costList>
    <Steel>100</Steel>
    <ComponentIndustrial>3</ComponentIndustrial>
  </costList>
  <designationCategory>Production</designationCategory>
  <hasInteractionCell>true</hasInteractionCell>
  <interactionCellOffset>(0,0,-1)</interactionCellOffset>
  <surfaceType>Item</surfaceType>
  <recipes>
    <li>MyMod_CustomRecipe</li>
  </recipes>
  <inspectorTabs>
    <li>ITab_Bills</li>
  </inspectorTabs>
  <comps>
    <li Class="CompProperties_Power">
      <compClass>CompPowerTrader</compClass>
      <shortCircuitInRain>true</shortCircuitInRain>
      <basePowerConsumption>200</basePowerConsumption>
    </li>
    <li Class="CompProperties_Flickable"/>
    <li Class="CompProperties_Breakdownable"/>
  </comps>
  <building>
    <spawnedConceptLearnOpportunity>BillsTab</spawnedConceptLearnOpportunity>
  </building>
  <constructionSkillPrerequisite>6</constructionSkillPrerequisite>
  <researchPrerequisites>
    <li>MyMod_CustomResearch</li>
  </researchPrerequisites>
</ThingDef>
```

### Custom Recipe (RecipeDef)

```xml
<RecipeDef>
  <defName>MyMod_CustomRecipe</defName>
  <label>craft custom item</label>
  <description>Craft a custom item from raw materials.</description>
  <jobString>Crafting custom item.</jobString>
  <workAmount>800</workAmount>
  <workSpeedStat>GeneralLaborSpeed</workSpeedStat>
  <workSkill>Crafting</workSkill>
  <workSkillLearnFactor>1.0</workSkillLearnFactor>
  <effectWorking>Cook</effectWorking>
  <soundWorking>Recipe_Machining</soundWorking>
  <ingredients>
    <li>
      <filter>
        <thingDefs>
          <li>Steel</li>
        </thingDefs>
      </filter>
      <count>50</count>
    </li>
    <li>
      <filter>
        <thingDefs>
          <li>ComponentIndustrial</li>
        </thingDefs>
      </filter>
      <count>2</count>
    </li>
  </ingredients>
  <fixedIngredientFilter>
    <thingDefs>
      <li>Steel</li>
      <li>ComponentIndustrial</li>
    </thingDefs>
  </fixedIngredientFilter>
  <products>
    <MyMod_CustomItem>1</MyMod_CustomItem>
  </products>
  <skillRequirements>
    <Crafting>5</Crafting>
  </skillRequirements>
  <recipeUsers>
    <li>MyMod_CustomBench</li>
  </recipeUsers>
  <researchPrerequisite>MyMod_CustomResearch</researchPrerequisite>
</RecipeDef>
```

### Custom Research (ResearchProjectDef)

```xml
<ResearchProjectDef>
  <defName>MyMod_CustomResearch</defName>
  <label>custom technology</label>
  <description>Unlocks the ability to craft custom items.</description>
  <baseCost>500</baseCost>
  <techLevel>Industrial</techLevel>
  <prerequisites>
    <li>Machining</li>
  </prerequisites>
  <researchViewX>8.00</researchViewX>
  <researchViewY>3.00</researchViewY>
</ResearchProjectDef>
```

### Custom Thought (ThoughtDef)

```xml
<ThoughtDef>
  <defName>MyMod_HappyThought</defName>
  <thoughtClass>Thought_MemorySocial</thoughtClass>
  <durationDays>2</durationDays>
  <stackLimit>3</stackLimit>
  <showBubble>true</showBubble>
  <stages>
    <li>
      <label>feeling grateful</label>
      <description>Someone did something nice for me.</description>
      <baseMoodEffect>5</baseMoodEffect>
      <baseOpinionOffset>10</baseOpinionOffset>
    </li>
  </stages>
  <nullifyingTraits>
    <li>Psychopath</li>
  </nullifyingTraits>
</ThoughtDef>
```

---

## Multi-Version XML with LoadFolders

When supporting multiple RimWorld versions that have different XML schemas, use version-specific folders:

```
MyMod/
  About/
  Common/
    Textures/
    Languages/
  1.5/
    Defs/
      ThingDefs.xml       # Uses 1.5-era field names
    Patches/
      Patches_1_5.xml
  1.6/
    Defs/
      ThingDefs.xml       # Uses 1.6-era field names
    Patches/
      Patches_1_6.xml
  LoadFolders.xml
```

```xml
<!-- LoadFolders.xml -->
<?xml version="1.0" encoding="utf-8" ?>
<loadFolders>
  <v1.5>
    <li>/</li>
    <li>Common</li>
    <li>1.5</li>
  </v1.5>
  <v1.6>
    <li>/</li>
    <li>Common</li>
    <li>1.6</li>
  </v1.6>
</loadFolders>
```

---

## Performance Considerations

1. **Combine XPaths**: One operation targeting `[defName="A" or defName="B" or defName="C"]` is faster than three separate operations.
2. **Prefer `Defs/` prefix** over `*/` or `//` -- it is the most efficient selector.
3. **Use PatchOperationSequence** with `PatchOperationTest` to avoid unnecessary operations.
4. **Minimize patch file count** -- fewer files means faster loading.
5. **Use MayRequire** instead of PatchOperationFindMod when adding simple conditional elements.
