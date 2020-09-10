# Getting Setup
This is a super bare-bones instruction on how to create a custom bridges for custom ships, more documentation to come. This assumes some basic familiarity with the Unity Editor. Questions or issues please let me know in the Discord: https://discord.gg/4aCZ56W

Assume that you already have the Unity Asset Creator Scene downloaded, if not see the main instructions here:
https://github.com/kenontherocks/BGVR-AssetCreator/wiki/How-To-Use-The-Unity-Scene-Asset-Builder-For-BattleGroupVR

### 1) Open the project and copy the bridge template
![](http://battlegroupvr.com/files/bridge/copybridgetemplate.jpg)
Open up the Unity project, in the project folder, navigate to /assets/prefabs/CustomBridge Template. In this folder you will find the template prefab for the bridge that will have all the starting setup. Copy this to your workfolder and rename it. Open the prefab for editing by double-clicking it.

### 2) Replace the contents of CabinHull
![](http://battlegroupvr.com/files/bridge/bridgeoverview.jpg)
Replace the contents of CabinHull with the visual models for the custom bridge. Remove any colliders or unnecessary components and just keep the textured meshes. The main setup of the custom bridge is the body itself, and the placeholder links to position the in-game objects.

### 3) Position the player prefab
![](http://battlegroupvr.com/files/bridge/playerplaceholder.jpg)
Position the player prefab, this will be replaced with the real player area, the size of the floor should be accurate to the size in-game. The player location should be as close to 0,0,0 as possible.
![](http://battlegroupvr.com/files/bridge/playeringame.jpg)

### 3) Position the bridge screens
![](http://battlegroupvr.com/files/bridge/screensplaceholder.jpg)
Position the three information screens, normally the ship stats are on the left, the center is the warnings, and right is speed and subsystems.
![](http://battlegroupvr.com/files/bridge/screensingame.jpg)

### 3) Position the crew members
![](http://battlegroupvr.com/files/bridge/crewmemberplaceholder.jpg)
Position the crew members, these are scaled correctly so the ass will need to align with the custom bridge seats. There are 3 required crew members: helm, coms and tactical. Any extra crew can be added to the Crew Extra Placeholder array. If you have no extra crew members, set the array size to zero.
![](http://battlegroupvr.com/files/bridge/crewingame.jpg)

### 4) Link all the placeholders
![](http://battlegroupvr.com/files/bridge/bridgelinks.jpg)
Assign the placeholder to the BridgeSetup script. All of these links except for Crew Extra Positions must be filled out.

### 5) Link your custom bridge asset to your ship
![](http://battlegroupvr.com/files/bridge/assignbridge.jpg)
Open up your custom ship prefab, in the ShipSetup script there will be a place to assign the custom bridge that will be used with this ship. Then build your asset bundle as usual and your bridge will be loaded if the flag ship is of this ship.

# Join the Discord
Modding support: https://discord.gg/4aCZ56W