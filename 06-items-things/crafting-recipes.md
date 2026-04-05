# Crafting and Recipes

This document covers RimWorld's crafting system -- RecipeDefs, ingredient management, the bill system, workbench integration, and research prerequisites.

## RecipeDef Overview

`RecipeDef` defines a production recipe: what ingredients go in, what products come out, which workbenches can execute it, and what skills are required. Recipes power all crafting, cooking, drug synthesis, smelting, and surgical operations.

### RecipeDef vs. recipeMaker

There are two ways to define recipes:

1. **Standalone RecipeDef** - A separate XML definition in `Defs/RecipeDefs/`. Full control over all fields.
2. **recipeMaker block** - A shorthand inside a ThingDef that auto-generates a RecipeDef for producing that item. Simpler but less flexible.

```xml
<!-- Approach 1: Standalone RecipeDef -->
<RecipeDef>
  <defName>Make_CustomItem</defName>
  <!-- ... full recipe definition ... -->
</RecipeDef>

<!-- Approach 2: recipeMaker in ThingDef (auto-generates RecipeDef) -->
<ThingDef>
  <defName>CustomItem</defName>
  <recipeMaker>
    <recipeUsers><li>TableMachining</li></recipeUsers>
  </recipeMaker>
  <costList>
    <Steel>20</Steel>
  </costList>
  <statBases>
    <WorkToMake>5000</WorkToMake>
  </statBases>
</ThingDef>
```

## RecipeDef Complete Field Reference

### Identity and Display

```xml
<RecipeDef>
  <defName>Make_CustomItem</defName>
  <label>make custom item</label>
  <description>Craft a custom item from raw materials.</description>
  <jobString>Making custom item.</jobString>  <!-- Present progressive text -->
</RecipeDef>
```

### Work and Skills

| Field | Type | Default | Description |
|---|---|---|---|
| `workAmount` | `float` | -1 | Ticks of work required. -1 uses product's WorkToMake stat |
| `workSpeedStat` | `StatDef` | -- | Stat governing crafting speed (e.g., GeneralLaborSpeed, CookSpeed, SmithingSpeed) |
| `efficiencyStat` | `StatDef` | -- | Stat affecting output quantity (used in butchery) |
| `workTableEfficiencyStat` | `StatDef` | -- | Workbench stat affecting efficiency |
| `workTableSpeedStat` | `StatDef` | -- | Workbench stat affecting speed |
| `workSkill` | `SkillDef` | -- | Skill that gains XP during crafting |
| `workSkillLearnFactor` | `float` | 1.0 | XP multiplier |
| `requiredGiverWorkType` | `WorkTypeDef` | -- | Required work type assignment for the pawn |

```xml
<RecipeDef>
  <defName>Make_CustomItem</defName>
  <workAmount>8000</workAmount>
  <workSpeedStat>GeneralLaborSpeed</workSpeedStat>
  <workSkill>Crafting</workSkill>
  <workSkillLearnFactor>1.5</workSkillLearnFactor>
  <skillRequirements>
    <Crafting>6</Crafting>
  </skillRequirements>
</RecipeDef>
```

### Skill Requirements

```xml
<skillRequirements>
  <Crafting>8</Crafting>      <!-- Minimum Crafting skill level -->
  <Intellectual>4</Intellectual>  <!-- Can require multiple skills -->
</skillRequirements>
```

Pawns below the required skill level cannot start the bill. The requirement is displayed in the bill UI.

### Effects and Sound

```xml
<effectWorking>Cook</effectWorking>         <!-- Visual effect while working -->
<soundWorking>Recipe_CookMeal</soundWorking> <!-- Audio while working -->
```

Common `effectWorking` values: `Cook`, `Smelt`, `Smith`, `Tailor`, `Sculpt`, `Butcher`, `Surgery`, `Research`.

## Ingredient System

### IngredientCount

Each ingredient entry specifies a filter (what items qualify) and a count (how many are needed):

```xml
<ingredients>
  <!-- Simple: specific item, specific count -->
  <li>
    <filter>
      <thingDefs>
        <li>Steel</li>
      </thingDefs>
    </filter>
    <count>30</count>
  </li>
  
  <!-- Category-based: any item in a category -->
  <li>
    <filter>
      <categories>
        <li>MeatRaw</li>
      </categories>
    </filter>
    <count>10</count>  <!-- 10 units of any raw meat -->
  </li>
  
  <!-- Mixed: multiple specific items as alternatives -->
  <li>
    <filter>
      <thingDefs>
        <li>Cloth</li>
        <li>Synthread</li>
        <li>DevilstrandCloth</li>
      </thingDefs>
    </filter>
    <count>50</count>  <!-- 50 of any listed textile -->
  </li>
</ingredients>
```

### ThingFilter

`ThingFilter` is a powerful filtering system used throughout RimWorld to define which items are valid. It supports categories, specific items, and exclusions.

```xml
<filter>
  <!-- Include by category -->
  <categories>
    <li>FoodRaw</li>
    <li>PlantFoodRaw</li>
  </categories>
  
  <!-- Include specific items -->
  <thingDefs>
    <li>InsectJelly</li>
  </thingDefs>
  
  <!-- Exclude specific items -->
  <disallowedThingDefs>
    <li>HumanMeat</li>
  </disallowedThingDefs>
  
  <!-- Exclude categories -->
  <disallowedCategories>
    <li>EggsFertilized</li>
  </disallowedCategories>
  
  <!-- Special filters -->
  <specialFiltersToAllow>
    <li>AllowPlantFood</li>
  </specialFiltersToAllow>
  <specialFiltersToDisallow>
    <li>AllowRotten</li>
  </specialFiltersToDisallow>
</filter>
```

### Filter Hierarchy

```
fixedIngredientFilter     -- Hard limit. Items not passing this never appear.
  |
  v
defaultIngredientFilter   -- Default selection on new bills. Subset of fixed.
  |
  v
Bill.ingredientFilter     -- Player-adjustable per-bill. Subset of fixed.
```

```xml
<RecipeDef>
  <fixedIngredientFilter>
    <categories>
      <li>FoodRaw</li>
    </categories>
    <disallowedCategories>
      <li>EggsFertilized</li>
    </disallowedCategories>
  </fixedIngredientFilter>
  <defaultIngredientFilter>
    <categories>
      <li>PlantFoodRaw</li>
    </categories>
  </defaultIngredientFilter>
  <allowMixingIngredients>true</allowMixingIngredients>
</RecipeDef>
```

### Ingredient Value Getters

RimWorld uses `IngredientValueGetter` classes to determine how ingredient amounts are counted:

| Class | Behavior |
|---|---|
| `IngredientValueGetter_Volume` | Default. 1 unit = 1 count |
| `IngredientValueGetter_Nutrition` | Count by nutrition value (for food recipes) |
| `IngredientValueGetter_Medicine` | Count by medical potency |

```xml
<RecipeDef>
  <ingredientValueGetterClass>IngredientValueGetter_Nutrition</ingredientValueGetterClass>
  <ingredients>
    <li>
      <filter>
        <categories><li>FoodRaw</li></categories>
      </filter>
      <count>0.5</count>  <!-- 0.5 nutrition worth of raw food -->
    </li>
  </ingredients>
</RecipeDef>
```

## Products and Output

### Standard Products

```xml
<products>
  <CustomItem>1</CustomItem>           <!-- Produces 1 CustomItem -->
</products>

<!-- Multiple products -->
<products>
  <CustomItem>2</CustomItem>
  <Slag>1</Slag>
</products>
```

### Special Products

For dynamic output (like butchering, which produces different meat based on the creature):

```xml
<specialProducts>
  <li>Butchery</li>    <!-- Auto-generates meat + leather from corpse -->
  <li>Smelted</li>     <!-- Auto-generates resources from smelted item -->
</specialProducts>
```

### Stuff Inheritance

When the product should inherit its stuff from an ingredient:

```xml
<productHasIngredientStuff>true</productHasIngredientStuff>
```

This is used for recipes like "make stone blocks" where the output stone type matches the input chunk type.

### Unfinished Things

For complex items that take a long time to craft, an intermediate unfinished state is used:

```xml
<unfinishedThingDef>UnfinishedGun</unfinishedThingDef>
```

The `UnfinishedThing` stores partial progress so work can be resumed later by the same pawn.

## RecipeWorker -- Custom Crafting Logic

### Default RecipeWorker

The base `RecipeWorker` handles standard crafting. Override it for custom behavior:

```csharp
public class RecipeWorker
{
    public RecipeDef recipe;
    
    // Called when the bill is completed
    public virtual void ConsumeIngredient(Thing ingredient, RecipeDef recipe,
                                           Map map) { }
    
    // Check if this recipe is available
    public virtual bool AvailableOnNow(Thing thing) => true;
    
    // Get the label for this recipe on a specific thing
    public virtual string GetLabelWhenUsedOn(Pawn pawn, BodyPartRecord part)
        => recipe.label;
}
```

### Custom RecipeWorker Example

```csharp
public class RecipeWorker_TransmuteGold : RecipeWorker
{
    public override void ConsumeIngredient(Thing ingredient,
        RecipeDef recipe, Map map)
    {
        // Custom consumption logic - maybe don't destroy the catalyst
        if (ingredient.def == MyDefOf.TransmutationCatalyst)
            return; // Keep the catalyst
        
        base.ConsumeIngredient(ingredient, recipe, map);
    }
}
```

```xml
<RecipeDef>
  <defName>TransmuteGold</defName>
  <workerClass>MyMod.RecipeWorker_TransmuteGold</workerClass>
  <!-- ... -->
</RecipeDef>
```

### Surgery RecipeWorkers

Surgical recipes use specialized workers:

| Worker Class | Purpose |
|---|---|
| `RecipeWorker` | Standard crafting |
| `Recipe_Surgery` | Base surgery class |
| `Recipe_InstallImplant` | Installing bionic/prosthetic parts |
| `Recipe_RemoveImplant` | Removing installed parts |
| `Recipe_InstallArtificialBodyPart` | Installing artificial body parts |
| `Recipe_RemoveBodyPart` | Amputating body parts |
| `Recipe_AdministerIngestible` | Force-feeding drugs/medicine |
| `Recipe_ExecuteByCut` | Execution by cutting |

### Surgery Recipe Example

```xml
<RecipeDef>
  <defName>InstallCustomImplant</defName>
  <label>install custom implant</label>
  <description>Install a custom neural implant.</description>
  <workerClass>Recipe_InstallImplant</workerClass>
  <jobString>Installing custom implant.</jobString>
  <workAmount>2500</workAmount>
  <ingredients>
    <li>
      <filter>
        <thingDefs>
          <li>CustomImplant</li>
        </thingDefs>
      </filter>
      <count>1</count>
    </li>
    <li>
      <filter>
        <categories>
          <li>Medicine</li>
        </categories>
      </filter>
      <count>1</count>
    </li>
  </ingredients>
  <fixedIngredientFilter>
    <thingDefs>
      <li>CustomImplant</li>
    </thingDefs>
    <categories>
      <li>Medicine</li>
    </categories>
  </fixedIngredientFilter>
  <appliedOnFixedBodyParts>
    <li>Brain</li>
  </appliedOnFixedBodyParts>
  <addsHediff>CustomImplantHediff</addsHediff>
  <surgerySuccessChanceFactor>0.95</surgerySuccessChanceFactor>
  <deathOnFailedSurgeryChance>0.05</deathOnFailedSurgeryChance>
  <skillRequirements>
    <Medicine>8</Medicine>
  </skillRequirements>
  <recipeUsers>
    <li>TableOperating</li>
  </recipeUsers>
  <researchPrerequisite>BionicsSimple</researchPrerequisite>
</RecipeDef>
```

## Bill System

Bills are runtime instances of recipes placed on workbenches. They represent the player's production orders.

### Bill Class Hierarchy

```
Bill (abstract)
  |--- Bill_Production      -- Standard crafting bills
  |       |--- Bill_ProductionWithUft  -- With unfinished thing support
  |
  |--- Bill_Medical          -- Surgery bills on pawns
```

### Bill_Production

```csharp
public class Bill_Production : Bill
{
    // Recipe this bill is for
    public RecipeDef recipe;
    
    // Configuration
    public int repeatCount;              // How many to produce
    public BillRepeatMode repeatMode;    // DoXTimes, Forever, TargetCount
    public int targetCount;              // For TargetCount mode
    public ThingFilter ingredientFilter; // Player-adjusted filter
    
    // Restrictions
    public Zone_Stockpile includeFromZone;  // Source stockpile restriction
    public FloatRange hpRange;              // HP filter for ingredients
    public QualityRange qualityRange;       // Quality filter for ingredients
    public Pawn pawnRestriction;            // Only this pawn can work it
    
    // Suspension
    public bool suspended;
    public bool paused;
    
    // Counter
    public RecipeWorkerCounter workerCounter;
    public int CountProducts(Bill_Production bill);
}
```

### BillRepeatMode

| Mode | Behavior |
|---|---|
| `RepeatCount` | Produce exactly N items, then stop |
| `Forever` | Produce indefinitely until manually stopped |
| `TargetCount` | Maintain a target stock level (checks map + stockpiles) |

### Bill Configuration in XML (via patches)

Bills are runtime objects, not defs. However, you can set up default bills through C# or Harmony patches:

```csharp
// Programmatically add a bill to a workbench
Building_WorkTable table = ...; // find the workbench
RecipeDef recipe = DefDatabase<RecipeDef>.GetNamed("Make_CustomItem");
Bill_Production bill = new Bill_Production(recipe);
bill.repeatMode = BillRepeatModeDefOf.Forever;
table.BillStack.AddBill(bill);
```

### BillStack

```csharp
public class BillStack : IExposable
{
    public List<Bill> Bills { get; }
    
    public void AddBill(Bill bill);
    public void RemoveBill(Bill bill);
    public void Reorder(Bill bill, int offset);  // Move up/down
    public void Delete(Bill bill);
    
    // Find next actionable bill
    public Bill GetFirstBillWithIngredients(Pawn pawn);
}
```

## Research Prerequisites

### ResearchProjectDef

Recipes and buildings can require research to unlock:

```xml
<ResearchProjectDef>
  <defName>CustomResearch</defName>
  <label>custom technology</label>
  <description>Unlock the ability to craft custom items.</description>
  <baseCost>1500</baseCost>          <!-- Research work amount -->
  <techLevel>Industrial</techLevel>
  <prerequisites>                     <!-- Required prior research -->
    <li>Machining</li>
  </prerequisites>
  <requiredResearchBuilding>HiTechResearchBench</requiredResearchBuilding>
  <requiredResearchFacilities>
    <li>MultiAnalyzer</li>
  </requiredResearchFacilities>
  <researchViewX>10.00</researchViewX>  <!-- Position on research tree -->
  <researchViewY>3.50</researchViewY>
</ResearchProjectDef>
```

### Linking Research to Recipes

```xml
<!-- On a RecipeDef -->
<RecipeDef>
  <researchPrerequisite>CustomResearch</researchPrerequisite>
</RecipeDef>

<!-- On a ThingDef (for buildings) -->
<ThingDef>
  <researchPrerequisites>
    <li>CustomResearch</li>
    <li>Machining</li>  <!-- Can require multiple -->
  </researchPrerequisites>
</ThingDef>

<!-- On a recipeMaker -->
<recipeMaker>
  <researchPrerequisite>CustomResearch</researchPrerequisite>
</recipeMaker>
```

### Checking Research Status in Code

```csharp
// Check if research is complete
if (Find.ResearchManager.GetProgress(MyDefOf.CustomResearch) 
    >= MyDefOf.CustomResearch.baseCost)
{
    // Research is complete
}

// Or use the simpler check
if (MyDefOf.CustomResearch.IsFinished)
{
    // Research is complete
}
```

## Workbench Integration

### Assigning Recipes to Workbenches

There are three ways to link recipes to workbenches:

#### Method 1: recipeUsers on the RecipeDef

```xml
<RecipeDef>
  <defName>Make_CustomItem</defName>
  <recipeUsers>
    <li>CustomWorkbench</li>
    <li>TableMachining</li>
  </recipeUsers>
</RecipeDef>
```

#### Method 2: recipes on the ThingDef

```xml
<ThingDef>
  <defName>CustomWorkbench</defName>
  <recipes>
    <li>Make_CustomItem</li>
    <li>Make_AnotherItem</li>
  </recipes>
</ThingDef>
```

#### Method 3: recipeMaker on the product ThingDef

```xml
<ThingDef>
  <defName>CustomItem</defName>
  <recipeMaker>
    <recipeUsers>
      <li>CustomWorkbench</li>
    </recipeUsers>
  </recipeMaker>
</ThingDef>
```

All three methods are equivalent at runtime. RimWorld merges them during def resolution.

### Adding Recipes to Vanilla Workbenches via Patches

Use XML patches to add your recipe to existing workbenches:

```xml
<Patch>
  <Operation Class="PatchOperationAdd">
    <xpath>/Defs/ThingDef[defName="TableMachining"]/recipes</xpath>
    <value>
      <li>Make_CustomItem</li>
    </value>
  </Operation>
</Patch>
```

Or add recipeUsers to your RecipeDef:

```xml
<Patch>
  <Operation Class="PatchOperationAdd">
    <xpath>/Defs/RecipeDef[defName="Make_CustomItem"]/recipeUsers</xpath>
    <value>
      <li>TableMachining</li>
    </value>
  </Operation>
</Patch>
```

## Quality Factors in Crafting

### How Quality is Determined

When a `CompProperties_Quality` is present on the product, quality is generated based on:

1. **Crafter's skill level** - Primary factor. Higher skill = higher average quality.
2. **Gaussian distribution** - Random roll with standard deviation 1.25 centered on skill-based mean.
3. **Inspiration** - `Inspired_Creativity` adds +2 quality grades.
4. **Work table bonuses** - Facilities linked via `CompAffectedByFacilities` may add bonuses.

### Controlling Quality Requirements on Bills

Players can restrict bill output by quality:

```csharp
// In Bill_Production
public QualityRange qualityRange;     // Min/max quality to accept
public FloatRange hpRange;            // Min/max HP percentage to accept
```

Items produced below the minimum quality can be set to:
- **Drop on floor** - Low quality items are dropped, not hauled to stockpile
- **Burn** - Destroyed automatically (via mod or manual discard)

## Complete Crafting Recipe Example

Here is a full example of a custom crafting recipe with all common fields:

```xml
<RecipeDef>
  <defName>Make_AdvancedComponent</defName>
  <label>make advanced component</label>
  <description>Assemble an advanced component from refined materials.</description>
  <jobString>Assembling advanced component.</jobString>
  <workAmount>12000</workAmount>
  <workSpeedStat>GeneralLaborSpeed</workSpeedStat>
  <workSkill>Crafting</workSkill>
  <workSkillLearnFactor>1.0</workSkillLearnFactor>
  <effectWorking>Smith</effectWorking>
  <soundWorking>Recipe_Machining</soundWorking>
  <unfinishedThingDef>UnfinishedComponent</unfinishedThingDef>
  <ingredients>
    <li>
      <filter>
        <thingDefs>
          <li>Steel</li>
        </thingDefs>
      </filter>
      <count>25</count>
    </li>
    <li>
      <filter>
        <thingDefs>
          <li>ComponentIndustrial</li>
        </thingDefs>
      </filter>
      <count>3</count>
    </li>
    <li>
      <filter>
        <thingDefs>
          <li>Gold</li>
        </thingDefs>
      </filter>
      <count>5</count>
    </li>
  </ingredients>
  <fixedIngredientFilter>
    <thingDefs>
      <li>Steel</li>
      <li>ComponentIndustrial</li>
      <li>Gold</li>
    </thingDefs>
  </fixedIngredientFilter>
  <products>
    <ComponentSpacer>1</ComponentSpacer>
  </products>
  <targetCountAdjustment>1</targetCountAdjustment>
  <skillRequirements>
    <Crafting>8</Crafting>
  </skillRequirements>
  <recipeUsers>
    <li>FabricationBench</li>
  </recipeUsers>
  <researchPrerequisite>AdvancedFabrication</researchPrerequisite>
  <conceptLearned>BillsTab</conceptLearned>
</RecipeDef>
```

## RecipeWorkerCounter

`RecipeWorkerCounter` determines how products are counted for `TargetCount` bill mode:

```csharp
public class RecipeWorkerCounter
{
    public RecipeDef recipe;
    
    // Count existing products on the map and in stockpiles
    public virtual int CountProducts(Bill_Production bill)
    {
        ThingDef product = recipe.products[0].thingDef;
        int count = bill.Map.resourceCounter.GetCount(product);
        return count;
    }
    
    // Whether this counter can use TargetCount mode
    public virtual bool CanCountProducts(Bill_Production bill)
    {
        return recipe.products.Count == 1;
    }
}
```

Override this for custom counting logic, such as counting items across multiple categories or locations.
