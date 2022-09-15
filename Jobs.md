## Mechanics Guide
- **Performance Items**

- These all work very similarly
- Stand next to the vehicle and use these items.
	- If the upgrade can not be put on the car, you will get a notification telling you so.
	- If it can, you will begin adding it to the vehicle.
- If you have an upgraded part already in the vehicle, adding a different level item will remove the previous upgrade from the car and place it in your inventory.
- The mechanic's `toolbox` item is used to remove these upgrades and set them back to stock.
- The items classed as performance items include:
```
- car_armor - "Vehicle Armor"
- brakes1 - "Performance Brakes"
- brakes2 - "GT Big Brakes"
- brakes3 - "Competition Brakes"
- engine1 - "Shonen Engine"
- engine2 - "V8 Engine"
- engine3 - "V10 Engine"
- engine4 - "V12 Engine"
- suspension1 - "Lowered Suspension"
- suspension2 - "Street Suspension"
- suspension3 - "Racing Suspension"
- suspension4 - "Rally Suspension"
- transmission1 - "Transmission Lvl 1"
- transmission2 - "Transmission Lvl 2"
- transmission3 - "Transmission Lvl 3"
- drifttires - "Drift Tires"
- bprooftires - "Bulletproof Tires"
- turbo - "Supercharger Turbo"
- headlights - "Xenon Headlights"
```
------------------
- **Cosmetic Items**

- These all work very similarly
- Stand next to or get in the vehicle and use these items, if options are available for the car this will bring up a menu that shows a list of possible cosmetics
- To reset back to default, use another of the same item, as you are putting the "stock" on
- The items classed as costmetic items include:
```
- bumper - "Vehicle Bumper"
- exhaust - "Vehicle Exhaust"
- externals - "Exterior Cosmetics"
- hood - "Vehicle Hood"
- horn - "Custom Vehicle Horn"
- internals - "Internal Cosmetics"
- livery - "Livery Roll"
- paintcan - "Vehicle Spray Can"
- customplate - "Customized Plates"
- rims - "Custom Wheel Rims"
- roof - "Vehicle Roof"
- rollcage - "Roll Cage"
- seat - "Seat Cosmetics"
- skirts - "Vehicle Skirts"
- spoiler - "Vehicle Spoiler"
- tires - "Drift Smoke Tires"
- tint_supplies - "Tint Supplies"
```

------------------
- **Mechanic Items**

- This is the list of rest of the items that come with this script
```
- toolbox - "Toolbox" - This is the scripts main way to control the performance modifications in a car.
- mechanic_tools - "Mechanic tools" - This is the script's main repair tools
- nos - "NOS Bottle" - My scripts Nitrous Canister
- noscan - "Empty NOS Bottle" - Empty Nitrous Canister
- ducttape - "Duct Tape" - A configurable repair item
- mechboard - "Mechanic Sheet" - Given as a list of changes when completing a preview of the vehicle
- underglow_controller - "Neon Controller"-  Controls underglow style and colour + xenon headlight colours
```

------------------
- **Toolbox**

- This is all about the item "toolbox" this item
- The toolbox is only usable by mechanics, if `Config.RequiresJob` is enabled
- This item can only be used **OUTSIDE** of a vehicle.
- This displays information about the vehicle's currently installed peformance modifications
	- It will attempt to grab information from qb-core's `vehicles.lua` to display vehicle names and the value, it does this by searching for a matching "model hash".
	- It will list the names and levels of each installed modification, and even if they can be installed on the vehicle at all.
	- If there is an installed item you can select it in the shown menu, then you will be the given a confirmation option to remove it. Doing so will set it back to stock and place the specific upgrade in your inventory.
- At the bottom of this menu is a quick shortcut to what is displayed by the `/checkmods` command, which displays a simple list of all possible cosmetic mods that can applied to the current vehicle

------------------
- **Mechanic Tools**

- This menu is activated by the item "mechanic_tools"
- Note: It tires to get all the information BEFORE the progressbars so if you don't get any animations, theres an error.
- It will start with an animated check of the engine and body for damage and then get a list what it found.
- How this menu fucntions is defined by the config options
	- `FreeRepair = true` will allow you to repair the car with no requirements
	- `StashRepair = true` will place a stash location for the mechanics to place their materials so they can be pulled from there and used when repairing
	- The locations for these mechanic stashes are set at the top of the file, the default is set to Gabz Tuners.
- When `qb-mechanicjob` is detected, it automatically attempts to load extra damages from this script
	- If you don't use it, only Engine and Body will be available to repair

------------------
- **Nitrous**

- Nitrous relies on three columns in the database `player_vehicles`
	- `hasnitro` - Wether the vehicle has Nitrous in or not
	- `noslevel` - The amount of nos that is in the vehicle (max 100)
	- `noscolour` - The RGB colours of the NOS Purge
- A vehicle's NOS is saved between server restarts for player owned vehicles
- To add NOS to a vehicle you will first need `Turbo` to be installed on the vehicle.
	- Then you will need a NOS cannister (`nos`) and to use it outside of the vehicle. This will start a skill check to install it.
- The NOS consists of two modes, these can be switched with `Left Ctrl`
	- Boost Mode
	- Purge Mode
- When in Boost Mode you can control the power with `Page Down` or `Page Up` and is activated with `Left Shift`
	- Level 1 - Standard NOS Boost
	- Level 2 - Increased acceleration + Boost
	- Level 3 - Greater acceleration + Boost
	- Boosting for too long will damage the engine and the greater the boost level the more damage that will be done
- When in Purge Mode, you will be able to activate purge spray's from your vehicle
	- `Page Down` or `Page Up` in this mode controls the the of spray (purely cosmetic)
	- Purging after boosting speeds up the cooldown and allows you to boost again sooner
- When the NOS is used up in a vehicle, the driver will receive an empty nos can, which can be refilled/crafted to make it full again.
- If you put in a new can before you run out of NOS in the vehicle you will also recieve an empty can.
- NOS can be installed on almost any vehicle
	- If it allows you to install `Turbo` you can install NOS
- The `manualPurgeLoc` table at the bottom of the file is the Manually placed Purge locations on vehicles
	- Currently I added Super cars beacuse their default placement was all over the place
	- Feel free to edit/add any and share these with others.
```
{ xOffset, yOffset, zOffset, xRotation, yRotation, zRotation },
```
------------------
- **Non-Mechanic repair benches**

- This file creates repair benches that can **ONLY** be used when there isn't any mechanics on duty.
- The benches are added to set locations at the top of this file
- They are activated by targetting with `qb-target` while in a car
- How the config.lua options are set will determine how the menu functions
	- `Config.ManualRepairCost` - This is the **SET** amount a vehicle repair will cost
	- `Config.ManualRepairBased` - when `true` this overrides the above and grabs the value of the vehicle from vehicles.lua
	- `Config.ManualRepairPercent` - The percentage of the vehicle value to be used. Default is `5`
	- `Config.repairEngine` - `true` repair engine + body, `false` repair body only
	- `Config.repairExtras` - `true` will attempt to repair extra damages from `qb-mechanicjob`
	- `Config.dutyMessage` - The excuse for why people can't repair while mechanics are on duty.
	- `Config.repairAnimate` - Animates the repair, better than a progress bar
	- `Config.repairSpeed` - How fast each repair step takes
- NOTE: People have reported this file causing issues with removing other qb-target locations in other files
	- I have no idea how or why.
	- Removing this file seems to fix it.

------------------
- **Emergency Repair Benches**

- This file creates repair/customisation benches for police
	- These are intended to be for Police/EMS players, but other job roles can be added easily
- It adds a bench to the set locations where they can repair and change a handful of cosmetics/extras.
- This is activated by using third eye/qb-target
- Note: I have been asked several times to add more options to this
	- There are so many different custom police cars that use a random modification to change a small thing on the vehicle.
	- At that point if I added more/all options it would just be another version of `qb-customs`

------------------
 **`/preview`**

- The preview system is shown by typing `/preview`
	- This system locks the vehicle in place
	- Shows a menu with all possible cosmetic changes for the current vehicle
	- You can close the menu to move the camera around
	- Typing `/preview` opens it again allowing you to continue
	- When complete, exit the vehicle and the preview will be classed as finished
- When exiting the vehicle, depending on the set config options you will recieve a list of the changes made
	- `Config.DiscordPreview` will attempt to print the list to a specified discord channel
	- `Config.PreviewPhone = true` will attempt to use the set phone system to send the player a phone email with the list
	- `Config.PreviewPhone = false` will spawn a item `mechboard` which when used will show the list of changes on screen
- Note: Spawning the `mechboard` item, trying to use it and then asking me why it's telling you not to spawn it shows you haven't read this-

--------------------------------------------------------------------------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------------------------------------------------