# Buildings

This document covers RimWorld's building system -- structures that pawns construct on the map, from walls and furniture to workbenches and turrets.

## Building Class Hierarchy

```
Thing
  |--- ThingWithComps
          |--- Building
                |--- Building_WorkTable      -- Production workbenches
                |--- Building_Bed            -- Beds and sleeping spots
                |--- Building_Door           -- Doors (auto/manual)
                |--- Building_TurretGun      -- Automated turrets
                |--- Building_Storage        -- Storage shelves/hoppers
                |--- Building_Art            -- Sculptures and art
                |--- Building_Grave          -- Graves and sarcophagi
                |--- Building_NutrientPasteDispenser  -- Food dispensers
                |--- Building_Battery        -- Power storage
                |--- Building_Trap           -- Spike traps
                |--- Building_SteamGeyser    -- Natural geysers
                |--- Frame                   -- Under construction
                |--- Blueprint               -- Planned construction
                     |--- Blueprint_Build
                     |--- Blueprint_Install
```

## BuildingProperties

The `BuildingProperties` block (the `<building>` tag in XML) contains all building-specific configuration fields. These are accessed in C# via `thing.def.building`.

### Core Properties

```xml
<building>
  <isEdifice>true</isEdifice>         <!-- Counts as a solid structure -->
  <claimable>true</claimable>         <!-- Can be claimed by factions -->
  <alwaysDeconstructible>false</alwaysDeconstructible>
  <isSittable>false</isSittable>      <!-- Pawns can sit here -->
  <expandHomeArea>true</expandHomeArea>  <!-- Expands home area when built -->
  <canPlaceOverWall>false</canPlaceOverWall>
  <canBuildNonEdificesUnder>true</canBuildNonEdificesUnder>
  <allowAutoroof>true</allowAutoroof>
  <repairable>true</repairable>
  <roofCollapseDamageMultiplier>1.0</roofCollapseDamageMultiplier>
  <buildingTags>
    <li>Production</li>
  </buildingTags>
</building>
```

### Bed Properties

```xml
<building>
  <bed_healPerDay>10</bed_healPerDay>
  <bed_defaultMedical>false</bed_defaultMedical>
  <bed_showSleeperBody>false</bed_showSleeperBody>
  <bed_humanlike>true</bed_humanlike>
  <bed_maxBodySize>9999</bed_maxBodySize>
  <bed_caravansCanUse>false</bed_caravansCanUse>
</building>
```

### Turret Properties

```xml
<building>
  <turretGunDef>Gun_MiniTurret</turretGunDef>
  <turretBurstWarmupTime>1.0</turretBurstWarmupTime>
  <turretBurstCooldownTime>4.8</turretBurstCooldownTime>
  <turretTopGraphicPath>Things/Building/Security/TurretMini_Top</turretTopGraphicPath>
  <turretTopDrawSize>3.0</turretTopDrawSize>
  <turretTopOffset>(0, 0)</turretTopOffset>
  <combatPower>45</combatPower>
</building>
```

### Storage Properties

```xml
<building>
  <fixedStorageSettings>
    <filter>
      <categories>
        <li>Root</li>
      </categories>
    </filter>
  </fixedStorageSettings>
  <defaultStorageSettings>
    <priority>Important</priority>
    <filter>
      <categories>
        <li>Foods</li>
      </categories>
    </filter>
  </defaultStorageSettings>
  <ignoreStoredThingsBeauty>true</ignoreStoredThingsBeauty>
  <preventDeteriorationOnTop>true</preventDeteriorationOnTop>
  <preventDeteriorationInside>true</preventDeteriorationInside>
</building>
```

### Mining/Natural Rock Properties

```xml
<building>
  <isNaturalRock>true</isNaturalRock>
  <isResourceRock>true</isResourceRock>
  <mineableThing>ChunkGranite</mineableThing>
  <mineableYield>25</mineableYield>
  <mineableNonMinedEfficiency>0.7</mineableNonMinedEfficiency>
  <mineableDropChance>1.0</mineableDropChance>
  <mineableYieldWasteable>true</mineableYieldWasteable>
  <mineableScatterCommonality>1.0</mineableScatterCommonality>
  <mineableScatterLumpSizeRange>(20, 40)</mineableScatterLumpSizeRange>
  <smoothedThing>SmoothedGranite</smoothedThing>
  <naturalTerrain>Granite_Rough</naturalTerrain>
  <leaveTerrain>Granite_Rough</leaveTerrain>
</building>
```

### Workbench Properties

```xml
<building>
  <unpoweredWorkTableWorkSpeedFactor>0.5</unpoweredWorkTableWorkSpeedFactor>
  <workSpeedPenaltyOutdoors>true</workSpeedPenaltyOutdoors>
  <workSpeedPenaltyTemperature>true</workSpeedPenaltyTemperature>
  <heatPerTickWhileWorking>0.1</heatPerTickWhileWorking>
  <wantsHopperAdjacent>false</wantsHopperAdjacent>
  <isMealSource>false</isMealSource>
</building>
```

### Door Properties

```xml
<building>
  <soundDoorOpenPowered>Door_OpenPowered</soundDoorOpenPowered>
  <soundDoorClosePowered>Door_ClosePowered</soundDoorClosePowered>
  <soundDoorOpenManual>Door_OpenManual</soundDoorOpenManual>
  <soundDoorCloseManual>Door_CloseManual</soundDoorCloseManual>
</building>
```

### Recreation Properties

```xml
<building>
  <joyKind>Gaming_Dexterity</joyKind>
  <watchBuildingStandDistanceRange>(1, 1)</watchBuildingStandDistanceRange>
  <watchBuildingStandRectWidth>3</watchBuildingStandRectWidth>
</building>
```

### Trap Properties

```xml
<building>
  <isTrap>true</isTrap>
  <trapDestroyOnSpring>true</trapDestroyOnSpring>
  <trapPeacefulWildAnimalsSpringChanceFactor>0.4</trapPeacefulWildAnimalsSpringChanceFactor>
  <trapDamageCategory>Sharp</trapDamageCategory>
  <trapUnarmedGraphicData>
    <texPath>Things/Building/Security/TrapUnarmed</texPath>
    <graphicClass>Graphic_Single</graphicClass>
  </trapUnarmedGraphicData>
</building>
```

### Agriculture Properties

```xml
<building>
  <sowTag>Hydroponic</sowTag>
  <defaultPlantToGrow>PlantRice</defaultPlantToGrow>
</building>
```

## Blueprint and Frame System

RimWorld construction follows a multi-stage process:

```
Player designates building
  |
  v
Blueprint_Build placed on map         -- Ghost image showing planned location
  |  (pawns haul materials to the blueprint)
  v
Frame spawned (replaces blueprint)    -- Physical frame accepting materials
  |  (constructor works on the frame)
  v
Building spawned (replaces frame)     -- Finished construction
```

### Blueprint

Blueprints are transparent ghost images showing where a building will be placed. They are created automatically from the ThingDef's `blueprintClass` field (defaults to `Blueprint_Build`).

```csharp
// Blueprint creation (simplified)
public static Blueprint_Build PlaceBlueprint(
    ThingDef thingDef, IntVec3 center, Map map, Rot4 rotation,
    Faction faction, ThingDef stuff)
{
    Blueprint_Build blueprint = (Blueprint_Build)ThingMaker.MakeThing(
        thingDef.blueprintDef);
    blueprint.SetFactionDirect(faction);
    GenSpawn.Spawn(blueprint, center, map, rotation);
    return blueprint;
}
```

Key fields that control blueprint behavior:

```xml
<ThingDef>
  <!-- BlueprintDef and FrameDef are auto-generated from the ThingDef -->
  <!-- Custom blueprint graphics can be specified: -->
  <building>
    <blueprintClass>Blueprint_Build</blueprintClass>
    <blueprintGraphicData>
      <texPath>Things/Building/MyBuilding_Blueprint</texPath>
      <graphicClass>Graphic_Single</graphicClass>
    </blueprintGraphicData>
  </building>
</ThingDef>
```

### Frame

Frames are the physical construction-in-progress. They accept materials and track work progress.

```csharp
public class Frame : Building
{
    // Materials needed and currently stored
    public List<ThingDefCountClass> MaterialsNeeded();
    
    // Work tracking
    public float WorkToBuild => def.entityDefToBuild.GetStatValueAbstract(
        StatDefOf.WorkToBuild, Stuff);
    public float WorkLeft;
    
    // Called when construction work is performed
    public void CompleteConstruction(Pawn worker);
}
```

### Construction Stats

```xml
<ThingDef>
  <statBases>
    <WorkToBuild>1500</WorkToBuild>   <!-- Ticks of work required -->
  </statBases>
  <costList>                          <!-- Material requirements -->
    <Steel>50</Steel>
    <ComponentIndustrial>2</ComponentIndustrial>
  </costList>
  <costStuffCount>20</costStuffCount> <!-- Stuff material amount -->
  <constructionSkillPrerequisite>4</constructionSkillPrerequisite>
  <designationCategory>Production</designationCategory>
  <designatorDropdown>MyGroup</designatorDropdown>
</ThingDef>
```

## Power System

RimWorld's power system is built on three core components: power generators, power consumers, and the power network that connects them.

### Power Network (PowerNet)

A `PowerNet` is a connected graph of power components linked by conduits. Each PowerNet tracks total supply and demand, distributing power proportionally when supply is insufficient.

```csharp
public class PowerNet
{
    public List<CompPower> connectors;        // All connected power comps
    public List<CompPowerTrader> powerComps;  // Consumers and producers
    public List<CompPowerBattery> batteryComps; // Batteries
    
    // Net energy flow this tick
    public float CurrentEnergyGainRate();
    public float CurrentStoredEnergy();
}
```

### CompPowerTrader (Power Consumer)

Used by buildings that consume electrical power.

```xml
<comps>
  <li Class="CompProperties_Power">
    <compClass>CompPowerTrader</compClass>
    <basePowerConsumption>200</basePowerConsumption>  <!-- Watts consumed -->
    <shortCircuitInRain>true</shortCircuitInRain>
  </li>
</comps>
```

```csharp
public class CompPowerTrader : CompPower
{
    // Current power state
    public bool PowerOn { get; }
    
    // Dynamic power consumption (can be modified at runtime)
    public float PowerOutput { get; set; }
    
    // Desired consumption (negative = consumption, positive = generation)
    public float DesiredPowerOutput { get; }
    
    // The connected power network
    public PowerNet PowerNet { get; }
}
```

### CompPowerPlant (Power Generator)

Used by buildings that generate power (solar panels, wind turbines, geothermal).

```xml
<comps>
  <li Class="CompProperties_Power">
    <compClass>CompPowerPlant</compClass>
    <basePowerConsumption>-1000</basePowerConsumption>  <!-- Negative = generates -->
    <transmitsPower>true</transmitsPower>
  </li>
</comps>
```

### CompPowerBattery

Stores excess power for later use.

```xml
<comps>
  <li Class="CompProperties_Battery">
    <storedEnergyMax>600</storedEnergyMax>
    <efficiency>0.5</efficiency>  <!-- Charge/discharge efficiency -->
  </li>
</comps>
```

### Power Conduits

Power conduits connect buildings into a PowerNet. Any building with `transmitsPower>true` in its CompProperties_Power acts as a conduit node.

### CompFlickable

Often paired with power components, CompFlickable adds an on/off toggle:

```xml
<comps>
  <li Class="CompProperties_Flickable"/>
</comps>
```

### CompRefuelable

An alternative to electrical power, used for fuel-burning buildings:

```xml
<comps>
  <li Class="CompProperties_Refuelable">
    <fuelConsumptionRate>4.0</fuelConsumptionRate>    <!-- Fuel per day -->
    <fuelCapacity>50</fuelCapacity>
    <fuelFilter>
      <thingDefs>
        <li>WoodLog</li>
      </thingDefs>
    </fuelFilter>
    <consumeFuelOnlyWhenUsed>true</consumeFuelOnlyWhenUsed>
    <showAllowAutoRefuelToggle>true</showAllowAutoRefuelToggle>
  </li>
</comps>
```

### CompBreakdownable

Adds random breakdown events requiring repair:

```xml
<comps>
  <li Class="CompProperties_Breakdownable"/>
</comps>
```

## Furniture

### Beds (Building_Bed)

```xml
<ThingDef ParentName="BedBase">
  <defName>CustomBed</defName>
  <label>custom bed</label>
  <thingClass>Building_Bed</thingClass>
  <size>(1,2)</size>
  <graphicData>
    <texPath>Things/Building/Furniture/Bed/Bed</texPath>
    <graphicClass>Graphic_Multi</graphicClass>
    <shaderType>CutoutComplex</shaderType>
    <drawSize>(2,2)</drawSize>
  </graphicData>
  <statBases>
    <MaxHitPoints>150</MaxHitPoints>
    <WorkToBuild>800</WorkToBuild>
    <BedRestEffectiveness>1.0</BedRestEffectiveness>
    <Comfort>0.72</Comfort>
    <ImmunityGainSpeedFactor>1.07</ImmunityGainSpeedFactor>
    <SurgerySuccessChanceFactor>1.0</SurgerySuccessChanceFactor>
  </statBases>
  <costStuffCount>40</costStuffCount>
  <stuffCategories>
    <li>Metallic</li>
    <li>Woody</li>
    <li>Stony</li>
  </stuffCategories>
  <building>
    <bed_showSleeperBody>true</bed_showSleeperBody>
    <bed_healPerDay>5</bed_healPerDay>
    <bed_humanlike>true</bed_humanlike>
  </building>
  <comps>
    <li Class="CompProperties_Quality"/>
    <li Class="CompProperties_AffectedByFacilities">
      <linkableFacilities>
        <li>EndTable</li>
        <li>Dresser</li>
      </linkableFacilities>
    </li>
  </comps>
  <designationCategory>Furniture</designationCategory>
</ThingDef>
```

### Tables and Chairs

Tables use the `surfaceType` field and chairs use `isSittable`:

```xml
<!-- Table -->
<ThingDef ParentName="FurnitureBase">
  <defName>CustomTable</defName>
  <thingClass>Building</thingClass>
  <size>(2,2)</size>
  <surfaceType>Eat</surfaceType>
  <building>
    <isSittable>false</isSittable>
  </building>
</ThingDef>

<!-- Chair -->
<ThingDef ParentName="FurnitureBase">
  <defName>CustomChair</defName>
  <thingClass>Building</thingClass>
  <size>(1,1)</size>
  <statBases>
    <Comfort>0.65</Comfort>
  </statBases>
  <building>
    <isSittable>true</isSittable>
  </building>
</ThingDef>
```

## Workbenches and Production

### Building_WorkTable

`Building_WorkTable` is the base class for all production buildings. It manages the bill queue and worker interaction.

```csharp
public class Building_WorkTable : Building, IBillGiver
{
    public BillStack BillStack { get; }     // Queue of production bills
    
    // IBillGiver interface
    public IEnumerable<IntVec3> IngredientStackCells { get; }
    public bool CurrentlyUsableForBills();
    public bool UsableForBillsAfterFueling();
}
```

### Complete Workbench Example

```xml
<ThingDef ParentName="BenchBase">
  <defName>CustomWorkbench</defName>
  <label>custom workbench</label>
  <description>A specialized workbench for crafting custom items.</description>
  <thingClass>Building_WorkTable</thingClass>
  <size>(3,1)</size>
  <graphicData>
    <texPath>Things/Building/Production/CustomWorkbench</texPath>
    <graphicClass>Graphic_Multi</graphicClass>
    <drawSize>(3.5, 1.5)</drawSize>
    <damageData>
      <cornerTL>Damage/Corner</cornerTL>
      <cornerTR>Damage/Corner</cornerTR>
      <cornerBL>Damage/Corner</cornerBL>
      <cornerBR>Damage/Corner</cornerBR>
    </damageData>
  </graphicData>
  <castEdgeShadows>true</castEdgeShadows>
  <staticSunShadowHeight>0.20</staticSunShadowHeight>
  <statBases>
    <MaxHitPoints>180</MaxHitPoints>
    <WorkToBuild>2500</WorkToBuild>
    <Flammability>1.0</Flammability>
    <Cleanliness>-5</Cleanliness>
  </statBases>
  <costStuffCount>75</costStuffCount>
  <stuffCategories>
    <li>Metallic</li>
    <li>Woody</li>
  </stuffCategories>
  <costList>
    <ComponentIndustrial>3</ComponentIndustrial>
  </costList>
  <fillPercent>0.5</fillPercent>
  <passability>PassThroughOnly</passability>
  <pathCost>70</pathCost>
  <hasInteractionCell>true</hasInteractionCell>
  <interactionCellOffset>(0,0,-1)</interactionCellOffset>
  <surfaceType>Item</surfaceType>
  <recipes>
    <li>MyCustomRecipe</li>
  </recipes>
  <inspectorTabs>
    <li>ITab_Bills</li>
  </inspectorTabs>
  <comps>
    <li Class="CompProperties_Power">
      <compClass>CompPowerTrader</compClass>
      <basePowerConsumption>200</basePowerConsumption>
    </li>
    <li Class="CompProperties_Flickable"/>
    <li Class="CompProperties_Breakdownable"/>
    <li Class="CompProperties_AffectedByFacilities">
      <linkableFacilities>
        <li>ToolCabinet</li>
      </linkableFacilities>
    </li>
    <li Class="CompProperties_Glower">
      <glowRadius>5</glowRadius>
      <glowColor>(73,123,138,0)</glowColor>
    </li>
  </comps>
  <building>
    <unpoweredWorkTableWorkSpeedFactor>0.5</unpoweredWorkTableWorkSpeedFactor>
    <heatPerTickWhileWorking>0.1</heatPerTickWhileWorking>
    <workSpeedPenaltyOutdoors>true</workSpeedPenaltyOutdoors>
  </building>
  <designationCategory>Production</designationCategory>
  <researchPrerequisites>
    <li>MyCustomResearch</li>
  </researchPrerequisites>
</ThingDef>
```

### WorkGiverDef for Workbenches

Every workbench needs a corresponding WorkGiverDef so pawns know to use it:

```xml
<WorkGiverDef>
  <defName>DoBillsCustomWorkbench</defName>
  <label>custom workbench work</label>
  <giverClass>WorkGiver_DoBill</giverClass>
  <workType>Crafting</workType>
  <priorityInType>100</priorityInType>
  <fixedBillGiverDefs>
    <li>CustomWorkbench</li>
  </fixedBillGiverDefs>
  <verb>craft at</verb>
  <gerund>crafting at</gerund>
  <requiredCapacities>
    <li>Manipulation</li>
  </requiredCapacities>
  <prioritizeSustains>true</prioritizeSustains>
</WorkGiverDef>
```

## Turrets and Defense Buildings

### Building_TurretGun

Turrets consist of two ThingDefs: the turret base (the building) and the turret gun (a hidden weapon definition).

```xml
<!-- Turret Gun (hidden weapon) -->
<ThingDef ParentName="BaseGun">
  <defName>Gun_CustomTurret</defName>
  <label>custom turret gun</label>
  <menuHidden>true</menuHidden>
  <graphicData>
    <texPath>Things/Item/Equipment/WeaponRanged/ChargeRifle</texPath>
    <graphicClass>Graphic_Single</graphicClass>
  </graphicData>
  <statBases>
    <AccuracyTouch>0.25</AccuracyTouch>
    <AccuracyShort>0.45</AccuracyShort>
    <AccuracyMedium>0.35</AccuracyMedium>
    <AccuracyLong>0.20</AccuracyLong>
    <RangedWeapon_Cooldown>2.66</RangedWeapon_Cooldown>
  </statBases>
  <verbs>
    <li>
      <verbClass>Verb_Shoot</verbClass>
      <hasStandardCommand>true</hasStandardCommand>
      <defaultProjectile>Bullet_CustomTurret</defaultProjectile>
      <warmupTime>0</warmupTime>
      <range>28.9</range>
      <burstShotCount>3</burstShotCount>
      <ticksBetweenBurstShots>8</ticksBetweenBurstShots>
      <soundCast>Shot_ChargeRifle</soundCast>
      <soundCastTail>GunTail_Light</soundCastTail>
      <muzzleFlashScale>9</muzzleFlashScale>
      <consumeFuelPerShot>1</consumeFuelPerShot>
    </li>
  </verbs>
</ThingDef>

<!-- Turret Base (building) -->
<ThingDef ParentName="BuildingBase">
  <defName>Turret_Custom</defName>
  <label>custom turret</label>
  <description>An automated turret for colony defense.</description>
  <thingClass>Building_TurretGun</thingClass>
  <drawerType>MapMeshAndRealTime</drawerType>
  <size>(1,1)</size>
  <graphicData>
    <texPath>Things/Building/Security/TurretMini_Base</texPath>
    <graphicClass>Graphic_Single</graphicClass>
    <drawSize>(3,3)</drawSize>
    <damageData>
      <rect>(0.2,0.2,0.6,0.6)</rect>
    </damageData>
    <shadowData>
      <volume>(0.27,0.25,0.27)</volume>
      <offset>(0,0,0)</offset>
    </shadowData>
  </graphicData>
  <altitudeLayer>Building</altitudeLayer>
  <statBases>
    <MaxHitPoints>120</MaxHitPoints>
    <WorkToBuild>1800</WorkToBuild>
    <Flammability>0.7</Flammability>
    <Mass>8</Mass>
    <ShootingAccuracyTurret>0.96</ShootingAccuracyTurret>
  </statBases>
  <tickerType>Normal</tickerType>
  <passability>PassThroughOnly</passability>
  <pathCost>50</pathCost>
  <fillPercent>0.4</fillPercent>
  <costList>
    <Steel>70</Steel>
    <ComponentIndustrial>3</ComponentIndustrial>
  </costList>
  <terrainAffordanceNeeded>Light</terrainAffordanceNeeded>
  <building>
    <combatPower>30</combatPower>
    <turretGunDef>Gun_CustomTurret</turretGunDef>
    <turretBurstWarmupTime>1.0</turretBurstWarmupTime>
    <turretBurstCooldownTime>4.8</turretBurstCooldownTime>
    <turretTopGraphicPath>Things/Building/Security/TurretMini_Top</turretTopGraphicPath>
    <turretTopDrawSize>3.0</turretTopDrawSize>
    <turretTopOffset>(0, 0.05)</turretTopOffset>
  </building>
  <comps>
    <li Class="CompProperties_Power">
      <compClass>CompPowerTrader</compClass>
      <basePowerConsumption>80</basePowerConsumption>
    </li>
    <li Class="CompProperties_Flickable"/>
    <li Class="CompProperties_Breakdownable"/>
    <li Class="CompProperties_Refuelable">
      <fuelConsumptionRate>1</fuelConsumptionRate>
      <fuelCapacity>30</fuelCapacity>
      <fuelFilter>
        <thingDefs>
          <li>Steel</li>
        </thingDefs>
      </fuelFilter>
      <showAllowAutoRefuelToggle>true</showAllowAutoRefuelToggle>
    </li>
    <li Class="CompProperties_Forbiddable"/>
  </comps>
  <designationCategory>Security</designationCategory>
  <constructionSkillPrerequisite>5</constructionSkillPrerequisite>
  <researchPrerequisites>
    <li>GunTurrets</li>
  </researchPrerequisites>
</ThingDef>
```

### Building_TurretGun C# Behavior

```csharp
public class Building_TurretGun : Building
{
    // The mounted gun thing (instantiated from turretGunDef)
    protected Thing gun;
    
    // Targeting
    public LocalTargetInfo CurrentTarget { get; }
    
    // Burst state
    private int burstCooldownTicksLeft;
    private int burstWarmupTicksLeft;
    
    // Key methods
    public override void Tick()
    {
        // 1. Check power and breakdown status
        // 2. Find target via AttackTargetFinder
        // 3. Warm up, then fire burst
        // 4. Apply cooldown between bursts
    }
    
    protected void TryStartShootSomething(bool canBeginBurstImmediately);
    protected void BurstComplete();
    protected LocalTargetInfo TryFindNewTarget();
}
```

## Storage Buildings

Storage buildings (shelves, hoppers) use `Building_Storage` or implement `ISlotGroupParent`:

```xml
<ThingDef ParentName="FurnitureBase">
  <defName>CustomShelf</defName>
  <label>custom shelf</label>
  <thingClass>Building_Storage</thingClass>
  <size>(2,1)</size>
  <statBases>
    <MaxHitPoints>100</MaxHitPoints>
    <WorkToBuild>600</WorkToBuild>
    <Mass>10</Mass>
  </statBases>
  <building>
    <preventDeteriorationOnTop>true</preventDeteriorationOnTop>
    <ignoreStoredThingsBeauty>true</ignoreStoredThingsBeauty>
    <fixedStorageSettings>
      <filter>
        <categories>
          <li>Root</li>
        </categories>
      </filter>
    </fixedStorageSettings>
    <defaultStorageSettings>
      <priority>Important</priority>
      <filter>
        <categories>
          <li>Manufactured</li>
        </categories>
      </filter>
    </defaultStorageSettings>
  </building>
  <inspectorTabs>
    <li>ITab_Storage</li>
  </inspectorTabs>
  <surfaceType>Item</surfaceType>
  <designationCategory>Furniture</designationCategory>
</ThingDef>
```

## Custom Building Implementation

### Step 1: Define the C# Class (if needed)

Only create a custom class if you need behavior beyond what comps provide:

```csharp
public class Building_CustomProcessor : Building_WorkTable
{
    private float progress;
    private bool isProcessing;
    
    public override void SpawnSetup(Map map, bool respawningAfterLoad)
    {
        base.SpawnSetup(map, respawningAfterLoad);
        if (!respawningAfterLoad)
        {
            progress = 0f;
            isProcessing = false;
        }
    }
    
    public override void Tick()
    {
        base.Tick();
        if (isProcessing)
        {
            CompPowerTrader power = this.TryGetComp<CompPowerTrader>();
            if (power != null && !power.PowerOn) return;
            
            progress += 1f / GenTicks.TicksPerRealSecond;
            if (progress >= 1f)
            {
                CompleteProcessing();
            }
        }
    }
    
    public override void ExposeData()
    {
        base.ExposeData();
        Scribe_Values.Look(ref progress, "progress", 0f);
        Scribe_Values.Look(ref isProcessing, "isProcessing", false);
    }
    
    private void CompleteProcessing()
    {
        Thing product = ThingMaker.MakeThing(MyDefOf.ProcessedItem);
        GenPlace.TryPlaceThing(product, Position, Map, ThingPlaceMode.Near);
        progress = 0f;
        isProcessing = false;
    }
    
    public override string GetInspectString()
    {
        string baseStr = base.GetInspectString();
        if (isProcessing)
            return $"{baseStr}\nProcessing: {progress:P0}";
        return baseStr;
    }
}
```

### Step 2: Define the ThingDef

```xml
<ThingDef ParentName="BuildingBase">
  <defName>CustomProcessor</defName>
  <label>custom processor</label>
  <thingClass>MyMod.Building_CustomProcessor</thingClass>
  <tickerType>Normal</tickerType>
  <!-- ... all building properties ... -->
</ThingDef>
```

### Step 3: Supporting Defs

A production building typically requires:

1. **ThingDef** - The building definition
2. **RecipeDefs** - What it can produce (see crafting-recipes.md)
3. **WorkGiverDef** - How pawns know to use it
4. **ResearchProjectDef** - Research prerequisite
5. **DesignationCategoryDef** - Where it appears in the architect menu

### DesignationCategoryDef

Place buildings into the architect menu:

```xml
<!-- Use a vanilla category -->
<designationCategory>Production</designationCategory>

<!-- Or create a custom one -->
<DesignationCategoryDef>
  <defName>MyModCategory</defName>
  <label>my mod</label>
  <order>500</order>  <!-- Position in the architect bar -->
</DesignationCategoryDef>
```

### Minifiable Buildings

Buildings that can be uninstalled and reinstalled as a package:

```xml
<ThingDef>
  <defName>PortableWorkbench</defName>
  <minifiedDef>MinifiedThing</minifiedDef>  <!-- Makes it uninstallable -->
  <building>
    <uninstallWork>200</uninstallWork>       <!-- Work to uninstall -->
  </building>
</ThingDef>
```

When uninstalled, the building becomes a `MinifiedThing` that can be hauled and reinstalled elsewhere. The `MinifiedThing` contains the original building inside its `innerContainer`.
