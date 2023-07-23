## About Autosort Lockers
Autosort lockers brings a method of sorting and organising your resources using Autosort Distributors, Autosort Receptacles, and Autosort Unloaders.

Autosort Distributors sort items that is deposited into it's inventory into Autosort Receptacles in a base or cyclops. This is achieved by applying filters to the Autosort Receptacles.

Autosort Receptacles receive items from Autosort Distributors and Autosort Unloaders based on the current applied filters. Typically the receptacles will start by accepting any and all items until filters are changed.

Autosort Unloaders act similarly to Autosort Distributors as it will sort and distribute items in its inventory, but will also unload items from all docked vehicles in the base or cyclops.

### Config Options
All config options can be changed in-game via the in-game mod options menu.
<table width="100% !important; display: inline-table;">
 <tr>
  <th>Option</th>
  <th>Description</th>
 </tr>
 <tr>
  <th>Easy Build Recipe</th>
  <th>Will change the recipe of all lockers to a trivial recipe instead.</th>
 </tr>
 <tr>
  <th>Sort Interval</th>
  <th>Will change how long it takes in-between sorting items</th>
 </tr>
 <tr>
  <th>Show All Items</th>
  <th>Whether to show all items in the item filters section of the filter picker menu, or to show a select few</th>
 </tr>
 <tr>
  <th>Autosort Width Size</th>
  <th>Sets how wide the inventory is of the Autosort Distributor</th>
 </tr>
 <tr>
  <th>Autosort Height Size</th>
  <th>Sets how tall the inventory is of the Autosort Distributor</th>
 </tr>
 <tr>
  <th>Receptacle Width Size</th>
  <th>Sets how wide the inventory is of the Autosort Receptacle</th>
 </tr>
 <tr>
  <th>Receptacle Height Size</th>
  <th>Sets how tall the inventory is of the Autosort Receptacle</th>
 </tr>
 <tr>
  <th>Standing Receptacle Width Size</th>
  <th>Sets how wide the inventory is of the Standing Autosort Receptacle</th>
 </tr>
 <tr>
  <th>Standign Receptacle Height Size</th>
  <th>Sets how tall the inventory is of the Standing Autosort Receptacle</th>
 </tr>
</table>

## Filter Entries
In the `Bepinex/plugins/AutosortLockers/Assets` folder, there is a file: `filter.json`.

If you find errors after adding any new entries, or after adding a new category, just delete the `filter.json` file and restart the game.

You can use the entries from the `Config Name` section of the table below to add to the categories in the file.

### Adding a new category
Below is an example of a category that you can use to add your own categories.

```  
   {
    "Category": "New Category Name",
    "Types": [
      "Bladderfish",
      "Titanium",
      "Quartz",
      "CreepvinePiece"
    ]
   },

```

### Developers Adding Items, Categories, or Individual Items at Runtime
Using Unity's built in messaging system you can use add your own items to categories, create new categories, and add to the individual items list.

You must add Autosort Lockers as a Soft Dependency `[BepInDependency("com.chadlymasterson.autosortlockers", DependencyFlags.SoftDependency)]`.

Whenever it mentions `string techtype`, this means the returned value from `TechType.ToString()`. For example, if we were to use `TechType.CreepvinePiece`, you would instead use `CreepvinePiece`.

| Subject           | Args                                   |
| :---------------  | :------------------------------------: |
| AddEntry          | `string categoryName, string techtype` |
| AddCategory       | `string categoryName`                  |
| AddIndividualItem | `string techtype`                      |

### Examples

`SendMessage("AutosortLockersAddCategory", new[] { "Brine Blade" }, SendMessageOptions.DontRequireReceiver);`

`SendMessage("AutosortLockersAddEntry", new[] { "Brine Blade", "BrineBlade" }, SendMessageOptions.DontRequireReceiver);`

`SendMessage("AutosortLockersAddEntry", new[] { "Brine Blade", "ConcentratedBrine" }, SendMessageOptions.DontRequireReceiver);`

### Table of TechTypes

<table width="100% !important; display: inline-table;">
    <tr>
        <th>Item</th>
        <th>TechType</th>
        <th>Config Name</th>
    </tr>
    <tr>
        <th>Quartz</th>
        <th>TechType.Quartz</th>
        <th>Quartz</th>
    </tr>
    <tr>
        <th>Scrap Metal</th>
        <th>TechType.ScrapMetal</th>
        <th>ScrapMetal</th>
    </tr>
    <tr>
        <th>Fiber Mesh</th>
        <th>TechType.FiberMesh</th>
        <th>FiberMesh</th>
    </tr>
    <tr>
        <th>Copper</th>
        <th>TechType.Copper</th>
        <th>Copper</th>
    </tr>
    <tr>
        <th>Lead</th>
        <th>TechType.Lead</th>
        <th>Lead</th>
    </tr>
    <tr>
        <th>Salt</th>
        <th>TechType.Salt</th>
        <th>Salt</th>
    </tr>
    <tr>
        <th>Mercury Ore</th>
        <th>TechType.MercuryOre</th>
        <th>MercuryOre</th>
    </tr>
    <tr>
        <th>Glass</th>
        <th>TechType.Glass</th>
        <th>Glass</th>
    </tr>
    <tr>
        <th>Titanium</th>
        <th>TechType.Titanium</th>
        <th>Titanium</th>
    </tr>
    <tr>
        <th>Silicone</th>
        <th>TechType.Silicone</th>
        <th>Silicone</th>
    </tr>
    <tr>
        <th>Gold</th>
        <th>TechType.Gold</th>
        <th>Gold</th>
    </tr>
    <tr>
        <th>Magnesium</th>
        <th>TechType.Magnesium</th>
        <th>Magnesium</th>
    </tr>
    <tr>
        <th>Sulphur</th>
        <th>TechType.Sulphur</th>
        <th>Sulphur</th>
    </tr>
    <tr>
        <th>Bleach</th>
        <th>TechType.Bleach</th>
        <th>Bleach</th>
    </tr>
    <tr>
        <th>Silver</th>
        <th>TechType.Silver</th>
        <th>Silver</th>
    </tr>
    <tr>
        <th>Titanium Ingot</th>
        <th>TechType.TitaniumIngot</th>
        <th>TitaniumIngot</th>
    </tr>
    <tr>
        <th>Copper Wire</th>
        <th>TechType.CopperWire</th>
        <th>CopperWire</th>
    </tr>
    <tr>
        <th>Wiring Kit</th>
        <th>TechType.WiringKit</th>
        <th>WiringKit</th>
    </tr>
    <tr>
        <th>Advanced Wiring Kit</th>
        <th>TechType.AdvancedWiringKit</th>
        <th>AdvancedWiringKit</th>
    </tr>
    <tr>
        <th>Crash Powder</th>
        <th>TechType.CrashPowder</th>
        <th>CrashPowder</th>
    </tr>
    <tr>
        <th>Diamond</th>
        <th>TechType.Diamond</th>
        <th>Diamond</th>
    </tr>
    <tr>
        <th>Lithium</th>
        <th>TechType.Lithium</th>
        <th>Lithium</th>
    </tr>
    <tr>
        <th>Plasteel Ingot</th>
        <th>TechType.PlasteelIngot</th>
        <th>PlasteelIngot</th>
    </tr>
    <tr>
        <th>Enameled Glass</th>
        <th>TechType.EnameledGlass</th>
        <th>EnameledGlass</th>
    </tr>
    <tr>
        <th>Power Cell</th>
        <th>TechType.PowerCell</th>
        <th>PowerCell</th>
    </tr>
    <tr>
        <th>Computer Chip</th>
        <th>TechType.ComputerChip</th>
        <th>ComputerChip</th>
    </tr>
    <tr>
        <th>Aluminum Oxide</th>
        <th>TechType.AluminumOxide</th>
        <th>AluminumOxide</th>
    </tr>
    <tr>
        <th>Hydrochloric Acid</th>
        <th>TechType.HydrochloricAcid</th>
        <th>HydrochloricAcid</th>
    </tr>
    <tr>
        <th>Magnetite</th>
        <th>TechType.Magnetite</th>
        <th>Magnetite</th>
    </tr>
    <tr>
        <th>Polyaniline</th>
        <th>TechType.Polyaniline</th>
        <th>Polyaniline</th>
    </tr>
    <tr>
        <th>Aramid Fibers</th>
        <th>TechType.AramidFibers</th>
        <th>AramidFibers</th>
    </tr>
    <tr>
        <th>Aerogel</th>
        <th>TechType.Aerogel</th>
        <th>Aerogel</th>
    </tr>
    <tr>
        <th>Benzene</th>
        <th>TechType.Benzene</th>
        <th>Benzene</th>
    </tr>
    <tr>
        <th>Lubricant</th>
        <th>TechType.Lubricant</th>
        <th>Lubricant</th>
    </tr>
    <tr>
        <th>Uraninite Crystal</th>
        <th>TechType.UraniniteCrystal</th>
        <th>UraniniteCrystal</th>
    </tr>
    <tr>
        <th>Reactor Rod</th>
        <th>TechType.ReactorRod</th>
        <th>ReactorRod</th>
    </tr>
    <tr>
        <th>Depleted Reactor Rod</th>
        <th>TechType.DepletedReactorRod</th>
        <th>DepletedReactorRod</th>
    </tr>
    <tr>
        <th>Precursor Ion Crystal</th>
        <th>TechType.PrecursorIonCrystal</th>
        <th>PrecursorIonCrystal</th>
    </tr>
    <tr>
        <th>Precursor Ion Crystal Matrix</th>
        <th>TechType.PrecursorIonCrystalMatrix</th>
        <th>PrecursorIonCrystalMatrix</th>
    </tr>
    <tr>
        <th>Kyanite</th>
        <th>TechType.Kyanite</th>
        <th>Kyanite</th>
    </tr>
    <tr>
        <th>Nickel</th>
        <th>TechType.Nickel</th>
        <th>Nickel</th>
    </tr>
    <tr>
        <th>Fins</th>
        <th>TechType.Fins</th>
        <th>Fins</th>
    </tr>
    <tr>
        <th>Tank</th>
        <th>TechType.Tank</th>
        <th>Tank</th>
    </tr>
    <tr>
        <th>Battery</th>
        <th>TechType.Battery</th>
        <th>Battery</th>
    </tr>
    <tr>
        <th>Knife</th>
        <th>TechType.Knife</th>
        <th>Knife</th>
    </tr>
    <tr>
        <th>Flashlight</th>
        <th>TechType.Flashlight</th>
        <th>Flashlight</th>
    </tr>
    <tr>
        <th>Beacon</th>
        <th>TechType.Beacon</th>
        <th>Beacon</th>
    </tr>
    <tr>
        <th>Builder</th>
        <th>TechType.Builder</th>
        <th>Builder</th>
    </tr>
    <tr>
        <th>Compass</th>
        <th>TechType.Compass</th>
        <th>Compass</th>
    </tr>
    <tr>
        <th>Air Bladder</th>
        <th>TechType.AirBladder</th>
        <th>AirBladder</th>
    </tr>
    <tr>
        <th>Pipe</th>
        <th>TechType.Pipe</th>
        <th>Pipe</th>
    </tr>
    <tr>
        <th>Thermometer</th>
        <th>TechType.Thermometer</th>
        <th>Thermometer</th>
    </tr>
    <tr>
        <th>Dive Reel</th>
        <th>TechType.DiveReel</th>
        <th>DiveReel</th>
    </tr>
    <tr>
        <th>Rebreather</th>
        <th>TechType.Rebreather</th>
        <th>Rebreather</th>
    </tr>
    <tr>
        <th>Radiation Suit</th>
        <th>TechType.RadiationSuit</th>
        <th>RadiationSuit</th>
    </tr>
    <tr>
        <th>Radiation Helmet</th>
        <th>TechType.RadiationHelmet</th>
        <th>RadiationHelmet</th>
    </tr>
    <tr>
        <th>Radiation Gloves</th>
        <th>TechType.RadiationGloves</th>
        <th>RadiationGloves</th>
    </tr>
    <tr>
        <th>Reinforced Dive Suit</th>
        <th>TechType.ReinforcedDiveSuit</th>
        <th>ReinforcedDiveSuit</th>
    </tr>
    <tr>
        <th>Scanner</th>
        <th>TechType.Scanner</th>
        <th>Scanner</th>
    </tr>
    <tr>
        <th>Fire Extinguisher</th>
        <th>TechType.FireExtinguisher</th>
        <th>FireExtinguisher</th>
    </tr>
    <tr>
        <th>Map Room Chip</th>
        <th>TechType.MapRoomHUDChip</th>
        <th>MapRoomHUDChip</th>
    </tr>
    <tr>
        <th>Pipe Surface Floater</th>
        <th>TechType.PipeSurfaceFloater</th>
        <th>PipeSurfaceFloater</th>
    </tr>
    <tr>
        <th>Cyclops Decoy</th>
        <th>TechType.CyclopsDecoy</th>
        <th>CyclopsDecoy</th>
    </tr>
    <tr>
        <th>Double Tank</th>
        <th>TechType.DoubleTank</th>
        <th>DoubleTank</th>
    </tr>
    <tr>
        <th>Reinforced Gloves</th>
        <th>TechType.ReinforcedGloves</th>
        <th>ReinforcedGloves</th>
    </tr>
    <tr>
        <th>Welder</th>
        <th>TechType.Welder</th>
        <th>Welder</th>
    </tr>
    <tr>
        <th>Seaglide</th>
        <th>TechType.Seaglide</th>
        <th>Seaglide</th>
    </tr>
    <tr>
        <th>Constructor</th>
        <th>TechType.Constructor</th>
        <th>Constructor</th>
    </tr>
    <tr>
        <th>Flare</th>
        <th>TechType.Flare</th>
        <th>Flare</th>
    </tr>
    <tr>
        <th>Stasis Rifle</th>
        <th>TechType.StasisRifle</th>
        <th>StasisRifle</th>
    </tr>
    <tr>
        <th>Propulsion Cannon</th>
        <th>TechType.PropulsionCannon</th>
        <th>PropulsionCannon</th>
    </tr>
    <tr>
        <th>Gravsphere</th>
        <th>TechType.Gravsphere</th>
        <th>Gravsphere</th>
    </tr>
    <tr>
        <th>Small Storage</th>
        <th>TechType.SmallStorage</th>
        <th>SmallStorage</th>
    </tr>
    <tr>
        <th>Laser Cutter</th>
        <th>TechType.LaserCutter</th>
        <th>LaserCutter</th>
    </tr>
    <tr>
        <th>Light</th>
        <th>TechType.LEDLight</th>
        <th>LEDLight</th>
    </tr>
    <tr>
        <th>Diamond Blade</th>
        <th>TechType.DiamondBlade</th>
        <th>DiamondBlade</th>
    </tr>
    <tr>
        <th>Heat Blade</th>
        <th>TechType.HeatBlade</th>
        <th>HeatBlade</th>
    </tr>
    <tr>
        <th>Lithium Ion Battery</th>
        <th>TechType.LithiumIonBattery</th>
        <th>LithiumIonBattery</th>
    </tr>
    <tr>
        <th>Plasteel Tank</th>
        <th>TechType.PlasteelTank</th>
        <th>PlasteelTank</th>
    </tr>
    <tr>
        <th>High Capacity Tank</th>
        <th>TechType.HighCapacityTank</th>
        <th>HighCapacityTank</th>
    </tr>
    <tr>
        <th>Ultra Glide Fins</th>
        <th>TechType.UltraGlideFins</th>
        <th>UltraGlideFins</th>
    </tr>
    <tr>
        <th>Swim Charge Fins</th>
        <th>TechType.SwimChargeFins</th>
        <th>SwimChargeFins</th>
    </tr>
    <tr>
        <th>Repulsion Cannon</th>
        <th>TechType.RepulsionCannon</th>
        <th>RepulsionCannon</th>
    </tr>
    <tr>
        <th>Water Filtration Suit</th>
        <th>TechType.WaterFiltrationSuit</th>
        <th>WaterFiltrationSuit</th>
    </tr>
    <tr>
        <th>Stasis Rifle Fragment</th>
        <th>TechType.StasisRifleFragment</th>
        <th>StasisRifleFragment</th>
    </tr>
    <tr>
        <th>Light Fragment</th>
        <th>TechType.LEDLightFragment</th>
        <th>LEDLightFragment</th>
    </tr>
    <tr>
        <th>Hull Reinforcement Module</th>
        <th>TechType.HullReinforcementModule</th>
        <th>HullReinforcementModule</th>
    </tr>
    <tr>
        <th>Power Upgrade Module</th>
        <th>TechType.PowerUpgradeModule</th>
        <th>PowerUpgradeModule</th>
    </tr>
    <tr>
        <th>Cyclops Hull Module</th>
        <th>TechType.CyclopsHullModule1</th>
        <th>CyclopsHullModule1</th>
    </tr>
    <tr>
        <th>Cyclops Hull Module</th>
        <th>TechType.CyclopsHullModule2</th>
        <th>CyclopsHullModule2</th>
    </tr>
    <tr>
        <th>Hatching Enzymes</th>
        <th>TechType.HatchingEnzymes</th>
        <th>HatchingEnzymes</th>
    </tr>
    <tr>
        <th>Cyclops Shield Module</th>
        <th>TechType.CyclopsShieldModule</th>
        <th>CyclopsShieldModule</th>
    </tr>
    <tr>
        <th>Cyclops Sonar Module</th>
        <th>TechType.CyclopsSonarModule</th>
        <th>CyclopsSonarModule</th>
    </tr>
    <tr>
        <th>Cyclops Seamoth Repair Module</th>
        <th>TechType.CyclopsSeamothRepairModule</th>
        <th>CyclopsSeamothRepairModule</th>
    </tr>
    <tr>
        <th>Cyclops Decoy Module</th>
        <th>TechType.CyclopsDecoyModule</th>
        <th>CyclopsDecoyModule</th>
    </tr>
    <tr>
        <th>Cyclops Fire Suppression Module</th>
        <th>TechType.CyclopsFireSuppressionModule</th>
        <th>CyclopsFireSuppressionModule</th>
    </tr>
    <tr>
        <th>Cyclops Thermal Reactor Module</th>
        <th>TechType.CyclopsThermalReactorModule</th>
        <th>CyclopsThermalReactorModule</th>
    </tr>
    <tr>
        <th>Cyclops Hull Module</th>
        <th>TechType.CyclopsHullModule3</th>
        <th>CyclopsHullModule3</th>
    </tr>
    <tr>
        <th>Luggage Bag</th>
        <th>TechType.LuggageBag</th>
        <th>LuggageBag</th>
    </tr>
    <tr>
        <th>Arcade Gorgetoy</th>
        <th>TechType.ArcadeGorgetoy</th>
        <th>ArcadeGorgetoy</th>
    </tr>
    <tr>
        <th>Lab Equipment</th>
        <th>TechType.LabEquipment1</th>
        <th>LabEquipment1</th>
    </tr>
    <tr>
        <th>Lab Equipment</th>
        <th>TechType.LabEquipment2</th>
        <th>LabEquipment2</th>
    </tr>
    <tr>
        <th>Lab Equipment</th>
        <th>TechType.LabEquipment3</th>
        <th>LabEquipment3</th>
    </tr>
    <tr>
        <th>Cap</th>
        <th>TechType.Cap1</th>
        <th>Cap1</th>
    </tr>
    <tr>
        <th>Cap</th>
        <th>TechType.Cap2</th>
        <th>Cap2</th>
    </tr>
    <tr>
        <th>Lab Container</th>
        <th>TechType.LabContainer</th>
        <th>LabContainer</th>
    </tr>
    <tr>
        <th>Lab Container</th>
        <th>TechType.LabContainer2</th>
        <th>LabContainer2</th>
    </tr>
    <tr>
        <th>Lab Container</th>
        <th>TechType.LabContainer3</th>
        <th>LabContainer3</th>
    </tr>
    <tr>
        <th>Starship Souvenir</th>
        <th>TechType.StarshipSouvenir</th>
        <th>StarshipSouvenir</th>
    </tr>
    <tr>
        <th>Poster Aurora</th>
        <th>TechType.PosterAurora</th>
        <th>PosterAurora</th>
    </tr>
    <tr>
        <th>Poster Exo Suit</th>
        <th>TechType.PosterExoSuit1</th>
        <th>PosterExoSuit1</th>
    </tr>
    <tr>
        <th>Poster Exo Suit</th>
        <th>TechType.PosterExoSuit2</th>
        <th>PosterExoSuit2</th>
    </tr>
    <tr>
        <th>Poster Kitty</th>
        <th>TechType.PosterKitty</th>
        <th>PosterKitty</th>
    </tr>
    <tr>
        <th>Seamoth Reinforcement Module</th>
        <th>TechType.SeamothReinforcementModule</th>
        <th>SeamothReinforcementModule</th>
    </tr>
    <tr>
        <th>Vehicle Power Upgrade Module</th>
        <th>TechType.VehiclePowerUpgradeModule</th>
        <th>VehiclePowerUpgradeModule</th>
    </tr>
    <tr>
        <th>Seamoth Solar Charge</th>
        <th>TechType.SeamothSolarCharge</th>
        <th>SeamothSolarCharge</th>
    </tr>
    <tr>
        <th>Vehicle Storage Module</th>
        <th>TechType.VehicleStorageModule</th>
        <th>VehicleStorageModule</th>
    </tr>
    <tr>
        <th>Seamoth Electrical Defense</th>
        <th>TechType.SeamothElectricalDefense</th>
        <th>SeamothElectricalDefense</th>
    </tr>
    <tr>
        <th>Vehicle Armor Plating</th>
        <th>TechType.VehicleArmorPlating</th>
        <th>VehicleArmorPlating</th>
    </tr>
    <tr>
        <th>Seamoth Torpedo Module</th>
        <th>TechType.SeamothTorpedoModule</th>
        <th>SeamothTorpedoModule</th>
    </tr>
    <tr>
        <th>Seamoth Sonar Module</th>
        <th>TechType.SeamothSonarModule</th>
        <th>SeamothSonarModule</th>
    </tr>
    <tr>
        <th>Whirlpool Torpedo</th>
        <th>TechType.WhirlpoolTorpedo</th>
        <th>WhirlpoolTorpedo</th>
    </tr>
    <tr>
        <th>Vehicle Hull Module</th>
        <th>TechType.VehicleHullModule1</th>
        <th>VehicleHullModule1</th>
    </tr>
    <tr>
        <th>Vehicle Hull Module</th>
        <th>TechType.VehicleHullModule2</th>
        <th>VehicleHullModule2</th>
    </tr>
    <tr>
        <th>Vehicle Hull Module</th>
        <th>TechType.VehicleHullModule3</th>
        <th>VehicleHullModule3</th>
    </tr>
    <tr>
        <th>Exosuit Jet Upgrade Module</th>
        <th>TechType.ExosuitJetUpgradeModule</th>
        <th>ExosuitJetUpgradeModule</th>
    </tr>
    <tr>
        <th>Exosuit Drill Arm Module</th>
        <th>TechType.ExosuitDrillArmModule</th>
        <th>ExosuitDrillArmModule</th>
    </tr>
    <tr>
        <th>Exosuit Thermal Reactor Module</th>
        <th>TechType.ExosuitThermalReactorModule</th>
        <th>ExosuitThermalReactorModule</th>
    </tr>
    <tr>
        <th>Gas Torpedo</th>
        <th>TechType.GasTorpedo</th>
        <th>GasTorpedo</th>
    </tr>
    <tr>
        <th>Exosuit Propulsion Arm Module</th>
        <th>TechType.ExosuitPropulsionArmModule</th>
        <th>ExosuitPropulsionArmModule</th>
    </tr>
    <tr>
        <th>Exosuit Grappling Arm Module</th>
        <th>TechType.ExosuitGrapplingArmModule</th>
        <th>ExosuitGrapplingArmModule</th>
    </tr>
    <tr>
        <th>Exosuit Torpedo Arm Module</th>
        <th>TechType.ExosuitTorpedoArmModule</th>
        <th>ExosuitTorpedoArmModule</th>
    </tr>
    <tr>
        <th>Exosuit Propulsion Arm Fragment</th>
        <th>TechType.ExosuitPropulsionArmFragment</th>
        <th>ExosuitPropulsionArmFragment</th>
    </tr>
    <tr>
        <th>Exosuit Grappling Arm Fragment</th>
        <th>TechType.ExosuitGrapplingArmFragment</th>
        <th>ExosuitGrapplingArmFragment</th>
    </tr>
    <tr>
        <th>Exosuit Torpedo Arm Fragment</th>
        <th>TechType.ExosuitTorpedoArmFragment</th>
        <th>ExosuitTorpedoArmFragment</th>
    </tr>
    <tr>
        <th>Exo Hull Module</th>
        <th>TechType.ExoHullModule1</th>
        <th>ExoHullModule1</th>
    </tr>
    <tr>
        <th>Exo Hull Module</th>
        <th>TechType.ExoHullModule2</th>
        <th>ExoHullModule2</th>
    </tr>
    <tr>
        <th>Map Room Upgrade Scan Range</th>
        <th>TechType.MapRoomUpgradeScanRange</th>
        <th>MapRoomUpgradeScanRange</th>
    </tr>
    <tr>
        <th>Map Room Upgrade Scan Speed</th>
        <th>TechType.MapRoomUpgradeScanSpeed</th>
        <th>MapRoomUpgradeScanSpeed</th>
    </tr>
    <tr>
        <th>Hole Fish</th>
        <th>TechType.HoleFish</th>
        <th>HoleFish</th>
    </tr>
    <tr>
        <th>Creepvine Seed Cluster</th>
        <th>TechType.CreepvineSeedCluster</th>
        <th>CreepvineSeedCluster</th>
    </tr>
    <tr>
        <th>Peeper</th>
        <th>TechType.Peeper</th>
        <th>Peeper</th>
    </tr>
    <tr>
        <th>Oculus</th>
        <th>TechType.Oculus</th>
        <th>Oculus</th>
    </tr>
    <tr>
        <th>Garry Fish</th>
        <th>TechType.GarryFish</th>
        <th>GarryFish</th>
    </tr>
    <tr>
        <th>Boomerang</th>
        <th>TechType.Boomerang</th>
        <th>Boomerang</th>
    </tr>
    <tr>
        <th>Eyeye</th>
        <th>TechType.Eyeye</th>
        <th>Eyeye</th>
    </tr>
    <tr>
        <th>Bladderfish</th>
        <th>TechType.Bladderfish</th>
        <th>Bladderfish</th>
    </tr>
    <tr>
        <th>Hoverfish</th>
        <th>TechType.Hoverfish</th>
        <th>Hoverfish</th>
    </tr>
    <tr>
        <th>Reginald</th>
        <th>TechType.Reginald</th>
        <th>Reginald</th>
    </tr>
    <tr>
        <th>Spadefish</th>
        <th>TechType.Spadefish</th>
        <th>Spadefish</th>
    </tr>
    <tr>
        <th>Floater</th>
        <th>TechType.Floater</th>
        <th>Floater</th>
    </tr>
    <tr>
        <th>Creepvine Piece</th>
        <th>TechType.CreepvinePiece</th>
        <th>CreepvinePiece</th>
    </tr>
    <tr>
        <th>Gas Pod</th>
        <th>TechType.GasPod</th>
        <th>GasPod</th>
    </tr>
    <tr>
        <th>Hoopfish</th>
        <th>TechType.Hoopfish</th>
        <th>Hoopfish</th>
    </tr>
    <tr>
        <th>Spinefish</th>
        <th>TechType.Spinefish</th>
        <th>Spinefish</th>
    </tr>
    <tr>
        <th>Lava Boomerang</th>
        <th>TechType.LavaBoomerang</th>
        <th>LavaBoomerang</th>
    </tr>
    <tr>
        <th>Lava Eyeye</th>
        <th>TechType.LavaEyeye</th>
        <th>LavaEyeye</th>
    </tr>
    <tr>
        <th>Jelly Plant</th>
        <th>TechType.JellyPlant</th>
        <th>JellyPlant</th>
    </tr>
    <tr>
        <th>Acid Mushroom</th>
        <th>TechType.AcidMushroom</th>
        <th>AcidMushroom</th>
    </tr>
    <tr>
        <th>Blood Oil</th>
        <th>TechType.BloodOil</th>
        <th>BloodOil</th>
    </tr>
    <tr>
        <th>White Mushroom</th>
        <th>TechType.WhiteMushroom</th>
        <th>WhiteMushroom</th>
    </tr>
    <tr>
        <th>Pink Mushroom</th>
        <th>TechType.PinkMushroom</th>
        <th>PinkMushroom</th>
    </tr>
    <tr>
        <th>Purple Rattle</th>
        <th>TechType.PurpleRattle</th>
        <th>PurpleRattle</th>
    </tr>
    <tr>
        <th>Sea Treader Poop</th>
        <th>TechType.SeaTreaderPoop</th>
        <th>SeaTreaderPoop</th>
    </tr>
    <tr>
        <th>Jeweled Disk Piece</th>
        <th>TechType.JeweledDiskPiece</th>
        <th>JeweledDiskPiece</th>
    </tr>
    <tr>
        <th>Coral Chunk</th>
        <th>TechType.CoralChunk</th>
        <th>CoralChunk</th>
    </tr>
    <tr>
        <th>Koosh Chunk</th>
        <th>TechType.KooshChunk</th>
        <th>KooshChunk</th>
    </tr>
    <tr>
        <th>Stalker Tooth</th>
        <th>TechType.StalkerTooth</th>
        <th>StalkerTooth</th>
    </tr>
    <tr>
        <th>Tree Mushroom Piece</th>
        <th>TechType.TreeMushroomPiece</th>
        <th>TreeMushroomPiece</th>
    </tr>
    <tr>
        <th>Bulbo Tree Piece</th>
        <th>TechType.BulboTreePiece</th>
        <th>BulboTreePiece</th>
    </tr>
    <tr>
        <th>Orange Mushroom Spore</th>
        <th>TechType.OrangeMushroomSpore</th>
        <th>OrangeMushroomSpore</th>
    </tr>
    <tr>
        <th>Purple Vase Plant Seed</th>
        <th>TechType.PurpleVasePlantSeed</th>
        <th>PurpleVasePlantSeed</th>
    </tr>
    <tr>
        <th>Acid Mushroom Spore</th>
        <th>TechType.AcidMushroomSpore</th>
        <th>AcidMushroomSpore</th>
    </tr>
    <tr>
        <th>White Mushroom Spore</th>
        <th>TechType.WhiteMushroomSpore</th>
        <th>WhiteMushroomSpore</th>
    </tr>
    <tr>
        <th>Pink Mushroom Spore</th>
        <th>TechType.PinkMushroomSpore</th>
        <th>PinkMushroomSpore</th>
    </tr>
    <tr>
        <th>Purple Rattle Spore</th>
        <th>TechType.PurpleRattleSpore</th>
        <th>PurpleRattleSpore</th>
    </tr>
    <tr>
        <th>Hanging Fruit</th>
        <th>TechType.HangingFruit</th>
        <th>HangingFruit</th>
    </tr>
    <tr>
        <th>Purple Vegetable</th>
        <th>TechType.PurpleVegetable</th>
        <th>PurpleVegetable</th>
    </tr>
    <tr>
        <th>Small Melon</th>
        <th>TechType.SmallMelon</th>
        <th>SmallMelon</th>
    </tr>
    <tr>
        <th>Melon</th>
        <th>TechType.Melon</th>
        <th>Melon</th>
    </tr>
    <tr>
        <th>Melon Seed</th>
        <th>TechType.MelonSeed</th>
        <th>MelonSeed</th>
    </tr>
    <tr>
        <th>Purple Brain Coral Piece</th>
        <th>TechType.PurpleBrainCoralPiece</th>
        <th>PurpleBrainCoralPiece</th>
    </tr>
    <tr>
        <th>Spike Plant Seed</th>
        <th>TechType.SpikePlantSeed</th>
        <th>SpikePlantSeed</th>
    </tr>
    <tr>
        <th>Blue Palm Seed</th>
        <th>TechType.BluePalmSeed</th>
        <th>BluePalmSeed</th>
    </tr>
    <tr>
        <th>Purple Fan Seed</th>
        <th>TechType.PurpleFanSeed</th>
        <th>PurpleFanSeed</th>
    </tr>
    <tr>
        <th>Small Fan Seed</th>
        <th>TechType.SmallFanSeed</th>
        <th>SmallFanSeed</th>
    </tr>
    <tr>
        <th>Purple Tentacle Seed</th>
        <th>TechType.PurpleTentacleSeed</th>
        <th>PurpleTentacleSeed</th>
    </tr>
    <tr>
        <th>Jelly Plant Seed</th>
        <th>TechType.JellyPlantSeed</th>
        <th>JellyPlantSeed</th>
    </tr>
    <tr>
        <th>Gabe Feather Seed</th>
        <th>TechType.GabeSFeatherSeed</th>
        <th>GabeSFeatherSeed</th>
    </tr>
    <tr>
        <th>Sea Crown Seed</th>
        <th>TechType.SeaCrownSeed</th>
        <th>SeaCrownSeed</th>
    </tr>
    <tr>
        <th>Membrain Tree Seed</th>
        <th>TechType.MembrainTreeSeed</th>
        <th>MembrainTreeSeed</th>
    </tr>
    <tr>
        <th>Pink Flower Seed</th>
        <th>TechType.PinkFlowerSeed</th>
        <th>PinkFlowerSeed</th>
    </tr>
    <tr>
        <th>Fern Palm Seed</th>
        <th>TechType.FernPalmSeed</th>
        <th>FernPalmSeed</th>
    </tr>
    <tr>
        <th>Orange Petals Plant Seed</th>
        <th>TechType.OrangePetalsPlantSeed</th>
        <th>OrangePetalsPlantSeed</th>
    </tr>
    <tr>
        <th>Eyes Plant Seed</th>
        <th>TechType.EyesPlantSeed</th>
        <th>EyesPlantSeed</th>
    </tr>
    <tr>
        <th>Red Green Tentacle Seed</th>
        <th>TechType.RedGreenTentacleSeed</th>
        <th>RedGreenTentacleSeed</th>
    </tr>
    <tr>
        <th>Purple Stalk Seed</th>
        <th>TechType.PurpleStalkSeed</th>
        <th>PurpleStalkSeed</th>
    </tr>
    <tr>
        <th>Red Basket Plant Seed</th>
        <th>TechType.RedBasketPlantSeed</th>
        <th>RedBasketPlantSeed</th>
    </tr>
    <tr>
        <th>Red Bush Seed</th>
        <th>TechType.RedBushSeed</th>
        <th>RedBushSeed</th>
    </tr>
    <tr>
        <th>Red Cone Plant Seed</th>
        <th>TechType.RedConePlantSeed</th>
        <th>RedConePlantSeed</th>
    </tr>
    <tr>
        <th>Shell Grass Seed</th>
        <th>TechType.ShellGrassSeed</th>
        <th>ShellGrassSeed</th>
    </tr>
    <tr>
        <th>Spotted Leaves Plant Seed</th>
        <th>TechType.SpottedLeavesPlantSeed</th>
        <th>SpottedLeavesPlantSeed</th>
    </tr>
    <tr>
        <th>Red Roll Plant Seed</th>
        <th>TechType.RedRollPlantSeed</th>
        <th>RedRollPlantSeed</th>
    </tr>
    <tr>
        <th>Purple Branches Seed</th>
        <th>TechType.PurpleBranchesSeed</th>
        <th>PurpleBranchesSeed</th>
    </tr>
    <tr>
        <th>Snake Mushroom Spore</th>
        <th>TechType.SnakeMushroomSpore</th>
        <th>SnakeMushroomSpore</th>
    </tr>
    <tr>
        <th>Precursor Key Blue</th>
        <th>TechType.PrecursorKey_Blue</th>
        <th>PrecursorKey_Blue</th>
    </tr>
    <tr>
        <th>Precursor Key Orange</th>
        <th>TechType.PrecursorKey_Orange</th>
        <th>PrecursorKey_Orange</th>
    </tr>
    <tr>
        <th>Precursor Key Purple</th>
        <th>TechType.PrecursorKey_Purple</th>
        <th>PrecursorKey_Purple</th>
    </tr>
    <tr>
        <th>Precursor Ion Power Cell</th>
        <th>TechType.PrecursorIonPowerCell</th>
        <th>PrecursorIonPowerCell</th>
    </tr>
    <tr>
        <th>Precursor Ion Battery</th>
        <th>TechType.PrecursorIonBattery</th>
        <th>PrecursorIonBattery</th>
    </tr>
    <tr>
        <th>Filtered Water</th>
        <th>TechType.FilteredWater</th>
        <th>FilteredWater</th>
    </tr>
    <tr>
        <th>Disinfected Water</th>
        <th>TechType.DisinfectedWater</th>
        <th>DisinfectedWater</th>
    </tr>
    <tr>
        <th>Cooked Peeper</th>
        <th>TechType.CookedPeeper</th>
        <th>CookedPeeper</th>
    </tr>
    <tr>
        <th>Cooked Hole Fish</th>
        <th>TechType.CookedHoleFish</th>
        <th>CookedHoleFish</th>
    </tr>
    <tr>
        <th>Cooked Garry Fish</th>
        <th>TechType.CookedGarryFish</th>
        <th>CookedGarryFish</th>
    </tr>
    <tr>
        <th>Cooked Reginald</th>
        <th>TechType.CookedReginald</th>
        <th>CookedReginald</th>
    </tr>
    <tr>
        <th>Cooked Bladderfish</th>
        <th>TechType.CookedBladderfish</th>
        <th>CookedBladderfish</th>
    </tr>
    <tr>
        <th>Cooked Hoverfish</th>
        <th>TechType.CookedHoverfish</th>
        <th>CookedHoverfish</th>
    </tr>
    <tr>
        <th>Cooked Spadefish</th>
        <th>TechType.CookedSpadefish</th>
        <th>CookedSpadefish</th>
    </tr>
    <tr>
        <th>Cooked Boomerang</th>
        <th>TechType.CookedBoomerang</th>
        <th>CookedBoomerang</th>
    </tr>
    <tr>
        <th>Cooked Eyeye</th>
        <th>TechType.CookedEyeye</th>
        <th>CookedEyeye</th>
    </tr>
    <tr>
        <th>Cooked Oculus</th>
        <th>TechType.CookedOculus</th>
        <th>CookedOculus</th>
    </tr>
    <tr>
        <th>Cooked Hoopfish</th>
        <th>TechType.CookedHoopfish</th>
        <th>CookedHoopfish</th>
    </tr>
    <tr>
        <th>Nutrient Block</th>
        <th>TechType.NutrientBlock</th>
        <th>NutrientBlock</th>
    </tr>
    <tr>
        <th>First Aid Kit</th>
        <th>TechType.FirstAidKit</th>
        <th>FirstAidKit</th>
    </tr>
    <tr>
        <th>Water Filtration Suit Water</th>
        <th>TechType.WaterFiltrationSuitWater</th>
        <th>WaterFiltrationSuitWater</th>
    </tr>
    <tr>
        <th>Big Filtered Water</th>
        <th>TechType.BigFilteredWater</th>
        <th>BigFilteredWater</th>
    </tr>
    <tr>
        <th>Cooked Spinefish</th>
        <th>TechType.CookedSpinefish</th>
        <th>CookedSpinefish</th>
    </tr>
    <tr>
        <th>Cooked Lava Eyeye</th>
        <th>TechType.CookedLavaEyeye</th>
        <th>CookedLavaEyeye</th>
    </tr>
    <tr>
        <th>Cooked Lava Boomerang</th>
        <th>TechType.CookedLavaBoomerang</th>
        <th>CookedLavaBoomerang</th>
    </tr>
    <tr>
        <th>Snack</th>
        <th>TechType.Snack1</th>
        <th>Snack1</th>
    </tr>
    <tr>
        <th>Snack</th>
        <th>TechType.Snack2</th>
        <th>Snack2</th>
    </tr>
    <tr>
        <th>Snack</th>
        <th>TechType.Snack3</th>
        <th>Snack3</th>
    </tr>
    <tr>
        <th>Coffee</th>
        <th>TechType.Coffee</th>
        <th>Coffee</th>
    </tr>
    <tr>
        <th>Cured Peeper</th>
        <th>TechType.CuredPeeper</th>
        <th>CuredPeeper</th>
    </tr>
    <tr>
        <th>Cured Hole Fish</th>
        <th>TechType.CuredHoleFish</th>
        <th>CuredHoleFish</th>
    </tr>
    <tr>
        <th>Cured Garry Fish</th>
        <th>TechType.CuredGarryFish</th>
        <th>CuredGarryFish</th>
    </tr>
    <tr>
        <th>Cured Reginald</th>
        <th>TechType.CuredReginald</th>
        <th>CuredReginald</th>
    </tr>
    <tr>
        <th>Cured Bladderfish</th>
        <th>TechType.CuredBladderfish</th>
        <th>CuredBladderfish</th>
    </tr>
    <tr>
        <th>Cured Hoverfish</th>
        <th>TechType.CuredHoverfish</th>
        <th>CuredHoverfish</th>
    </tr>
    <tr>
        <th>Cured Spadefish</th>
        <th>TechType.CuredSpadefish</th>
        <th>CuredSpadefish</th>
    </tr>
    <tr>
        <th>Cured Boomerang</th>
        <th>TechType.CuredBoomerang</th>
        <th>CuredBoomerang</th>
    </tr>
    <tr>
        <th>Cured Eyeye</th>
        <th>TechType.CuredEyeye</th>
        <th>CuredEyeye</th>
    </tr>
    <tr>
        <th>Cured Oculus</th>
        <th>TechType.CuredOculus</th>
        <th>CuredOculus</th>
    </tr>
    <tr>
        <th>Cured Hoopfish</th>
        <th>TechType.CuredHoopfish</th>
        <th>CuredHoopfish</th>
    </tr>
    <tr>
        <th>Cured Spinefish</th>
        <th>TechType.CuredSpinefish</th>
        <th>CuredSpinefish</th>
    </tr>
    <tr>
        <th>Cured Lava Eyeye</th>
        <th>TechType.CuredLavaEyeye</th>
        <th>CuredLavaEyeye</th>
    </tr>
    <tr>
        <th>Cured Lava Boomerang</th>
        <th>TechType.CuredLavaBoomerang</th>
        <th>CuredLavaBoomerang</th>
    </tr>
    <tr>
        <th>Map Room Camera</th>
        <th>TechType.MapRoomCamera</th>
        <th>MapRoomCamera</th>
    </tr>
    <tr>
        <th>Poster</th>
        <th>TechType.Poster</th>
        <th>Poster</th>
    </tr>
</table>
