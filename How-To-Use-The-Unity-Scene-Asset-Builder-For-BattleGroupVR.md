# Getting Setup
This is a super bare-bones instruction on how to create a custom ship, more documentation to come. This assumes some basic familiarity with the Unity Editor. Questions or issues please let me know in the Discord: https://discord.gg/4aCZ56W

Leytra has made a template and video explaining the process: https://www.youtube.com/watch?v=2jrUw9ZpNzk

### 1) Download the BGVR-AssetsCreator.zip
https://github.com/kenontherocks/BGVR-AssetCreator/archive/master.zip
If you want to keep up to date, use GIT CLONE to download instead and GIT PULL to easily update whenever a new version comes out, assumes basic knowledge of GIT.

### 2) Download and install Unity 2019.3
https://unity3d.com/get-unity/download/archive

### 3) Unzip the BGVR-AssetsCreator into a folder of your choice
### 4) Open the project in Unity

![](http://battlegroupvr.com/files/0open-unity.jpg)

In the default project, there are two examples (munificent frigate and recusant destroyer from Star Wars) found under /prefabs. The goal of this scene is to set up ship models and input the information needed to then bundle them into a Unity Asset Bundle to be opened by BattleGroupVR.

# Setting Up Your First Ship
A ship is currently made up of a 3D model, a material that contains the textures, engine particle flares, placeholder objects for bridge and weapons/components, and a general information unity script for the ship's stats.

### 1) Download a model from somewhere
![](http://battlegroupvr.com/files/1download-model.jpg)
In these examples, I got them off SketchFab: https://sketchfab.com/3d-models/recusant-class-destroyer-bc9b60e91bfd4dc5bf73c86940c8ca8e
You will need to make sure the model format is in something Unity can accept, this is FBX, OBJ or 3DS usually.

### 2) Bring the model into Unity along with all of its textures
![](http://battlegroupvr.com/files/2copyfilesv2.jpg)
Unzip the model pack, and copy all the contents into the /workspace folder within the project, you can create a new folder there for this specific ship. Make sure the textures are copied as well.

### 3) Use one of the premade ships as a template
![](http://battlegroupvr.com/files/3duplicateship.jpg)
Go to /prefabs folder and duplicate one of the ship prefabs (CTRL+D) and rename it to your new ship. Then double-click on this new clone to open the prefab up for editing.

### 4) Load your model into the new prefab
![](http://battlegroupvr.com/files/4loadmodelbodyprefab.jpg)
Drag your model file from /workspace/yournewship into the edit prefab scene, preferably at the bottom of the hierarchy in the root. Attach your new material to the model.

The prefab structure looks like this:
ROOT (yournewship) = this contains the ship stats script and all the colliders.
* body = container for your model, transform needs to be default - positioned, rotated to 0,0,0, scaled to 1,1,1.
  * yourmodelgoeshere = drag your model into this location as a child of body
* bridgeplaceholder = this is a placeholder object to represent where the bridge will be attached
* engineflare = this is the parent object for the engine flares, this holds the audio clip and source for the engine noise
  * engineflares1 = there will be multiple flares here, see /default assets for stock flares
  * engineflares2
* weaponsetup = this is the parent object for holding all the component and weapon placeholders
  * turret1 = there will be multiple placeholder objects here, they all contain a place holder script to record what type of component this will be replaced with
  * turret2
  * turret3
  * engine

### 4B) Setup new material
![](http://battlegroupvr.com/files/4bcreatenewmaterial.jpg)
Create a new material (Universal Render Pipeline/Lit) and attach the base texture, normal maps, emissions if it has any to the new material.
![](http://battlegroupvr.com/files/4cmaterialsassign.jpg)
Assign the completed material to the mesh by dragging onto the model in the scene or on the left hierarchy. You may have to repeat this process if the mesh is setup with multiple materials.

### 5) Size up your model
![](http://battlegroupvr.com/files/5createsizingcube.jpg)
Find out how long your ship is supposed to be, each unit within Unity is 1 meter. For example, the Recusant destroyer is 1187m long. Create a new cube in the root of the hierarchy (Right-click in the object list window, 3d Object -> Cube), then center it and change its Z-axis to the target length. You can use this cube as a measuring stick.
![](http://battlegroupvr.com/files/5sizemeshtocube.jpg)
Now scale your model inside of "body" to the appropriate scale and position so that it's center of gravity lines up with the center of the measuring cube. You can change the position, rotation, and scale of anything inside of "body" but not "body" itself.

### 6) Position your engine flares
![](http://battlegroupvr.com/files/6engine-flares.jpg)
Reposition the "engineflare" object to be the center of where the engine noise would come from. Then the individual particle flares can be positioned as needed. There is a script on each flare to scale the effect. Also, see /default assets for other types of flares and the default engine noise. Create/clone as needed.

### 7) Position the bridgeplaceholder
![](http://battlegroupvr.com/files/7bridgepos.jpg)
Position the "bridgeplaceholder" where the bridge would be attached. Its best to place it a bit forward and above of where it would actually be since you do not want the bridge to be attached inside the model (unless the ship model does not have any inward facing polys).

### 8) Setup weapons and components
![](http://battlegroupvr.com/files/8setupturretsv2.jpg)
Copy/delete and reposition the ship components within "weaponsetup". Each placeholder has a script that defines what kind of slot this is, its firing arc if it is a turret and replacement sound effects. Weapons can be oriented in any direction/orientation and that would be its starting zero arc position. Use the default equipment to select the weapon that starts in this slot when spawned, otherwise, it will be empty until a user configs it. Must be the exact proper name that appears in the default in-game Equipment select list: [BGVR Equipment List](https://github.com/kenontherocks/BGVR-AssetCreator/wiki/BGVR-Equipment-List)
Custom weapons also in the future. Unpack all the component prefabs by right-clicking the blue prefabs in the hierarchy and selecting "Unpack All".

### 9) Link your placeholders and fill out the ship stats
![](http://battlegroupvr.com/files/9linkup.jpg)
In the root object, there is a ShipSetup component that will need to be filled out. Hover over each of the variable names for a tooltip of requirements. Link the engineflare, bridgeplaceholder, weaponsetup, and body to the corresponding variables by dragging and dropping the object from the hierarchy list into the inspector slot. **The shipClass must be named the same as your Asset Bundle package.** So if your shipclass="recusantdestroyer", then your asset bundle will also be named "recusantdestroyer".

### Balance Sheet
Use this BALANCE SHEET for an idea of the numbers used in the regular game so your ship is not too OP:
[https://docs.google.com/spreadsheets/d/1k7wmlSfdkfWYe98p-h_Dfdj7WkhHc9AcPeDcw2-qatQ/edit?usp=sharing](https://docs.google.com/spreadsheets/d/1k7wmlSfdkfWYe98p-h_Dfdj7WkhHc9AcPeDcw2-qatQ/edit?usp=sharing)
Try to keep active abilities to less than 3 per ship. As the hand menu only has room for 3 + 1 captain ability. There is an overflow hand menu tab that shows more but it is not ideal.

Be sure to set the ship's size XYZ, this is used to determine the shield bubble around the ship as well as a few other things.

### Signing your creation
![](http://battlegroupvr.com/files/autosign.jpg)
If you want to protect your assetbundle and only allow your STEAM account to upload to the workshop, you can bind your steam account id by entering your STEAMUSERID or clicking the AUTOSIGN which will lookup your ID (you must be connected to STEAM). A blank or zero bind id will allow anyone to upload this asset to the workshop.

### 10) Add box colliders
![](http://battlegroupvr.com/files/10setupcolliders.jpg)
In the root there will be several box collider unity components. Delete/add/edit them to line up with the general profile of your ship model. Only use box colliders. They don't have to be super accurate, the general shape will be fine.
![](http://battlegroupvr.com/files/subcolliders.jpg)
If you need to rotate colliders, create a subfolder in the hierarchy within the body, and use empty game objects with colliders to make better shapes.
 
### 11) Save your ship prefab
![](http://battlegroupvr.com/files/11saveprefab.jpg)
The prefab exit window should be a save button or just hit CTRL+S. Exit out of prefab exit mode by clicking the back arrow above the root of your prefab hierarchy window.

### 12) Preview Screenshot
![](http://battlegroupvr.com/files/12screenshot.jpg)
Take a screenshot of your new ship to use as the preview image, it should be less the 1MB, PNG and square. There is a script in the "screenshot camera" in Ship Setup Scene that kinda does this but it's not very good. **It must be named preview-[yourassetname].png and be placed next to your final asset bundle file.** Example: preview-recusantdestroyer.png
You can hide any Mesh Renders for placeholder objects like the bridge so it doesn't show up in the preview image.

### 13) Setup your asset bundle
![](http://battlegroupvr.com/files/13setupassetbundle1.jpg)
Select your new prefab in the file browser under /prefabs. In the preview window (default lower right) you will see your ship and at the bottom will be a dropdown labeled AssetBundle [None]. Click the dropdown and select New Asset Bundle and enter in asset pack name of your new ship. Sometimes it gets stuck after you create a new one and you need to click out and back in order to type. Once you have given a name, you can now assign your prefab to that asset bundle.
![](http://battlegroupvr.com/files/13setupassetbundle2.jpg)
Assign all your custom media (ship model, textures, sound fx) to this asset bundle by selecting it in the file browser and using the same dropdown to pick the new bundle. **The Asset Bundle must be named the same as your shipClass.**

### 14) Export your asset bundle
![](http://battlegroupvr.com/files/14exportassetbundle.jpg)
In the folder /prefab, right-click your finished ship prefab, AssetBundles -> Build AssetBundles From Selection.
This will compile your new asset and export it out to BGVR-AssetCreator\AssetBundles\Windows. The folder should automatically open once it is finished.
Copy/move the Asset Bundle (which will be named after your prefab with no extension) along with your preview image to a new folder within the game data folder. For STEAM, it is found here: C:\Users\[yourcomputername]\AppData\LocalLow\SpaceOwl Games\BattleGroupVR\customassets\yournewship

![](http://battlegroupvr.com/files/15movetofolder.jpg)
So you should have:
...SpaceOwl Games\BattleGroupVR\customassets\yourship\yourshipasset
...SpaceOwl Games\BattleGroupVR\customassets\yourship\yourshipasset-preview.png
Anything not within a folder just in the root of /customassets will not be loaded.

# Loading Your Ship In-Game
Now that you have exported your asset bundle to the correct path, time to fire up the game and see if this works

### 1) Startup BattleGroupVR
### 2) Start a Skirmish editor
### 3) Above the ship list will be a button called "custom", click this
### 4) If you did everything correctly, your ships will appear as items to select like any other ship
### 5) Configure them and place them on the map and the rest is as usual.


# Loading Your Ship To The Steam Workshop
Once you have your ship configured properly and it's ready to be shared with the universe you can post your creation to the STEAM Workshop.

### 1) From the lobby, enter WORKSHOP
### 2) On the right-side panel, there will be a button for "local assets". This will access your /customassets folder.
### 3) All your ships will be loaded in the center, select the one you wish to publish.
### 4) On the left-hand side it will show the details of your asset and a big UPLOAD button. Once the upload completes it should show up in "browse" in a few minutes. The upload button will now change to "update" when you want to update the files. Others will now be able to subscribe and download your asset for use in their skirmishes.


# Troubleshooting - this ain't working, wtf
Here are some things to check if something is not working right.

### My model is pink in the editor, wtf
Make sure Unity is using the Universal Render Pipeline and all the materials are upgraded:
Unity 2019.3:

edit -> project settings -> graphics -> scriptable render pipeline settings - make sure the URP asset is assigned, if not create one. [How to create URP asset in Unity](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@7.1/manual/configuring-universalrp-for-use.html)

edit -> render settings -> universal pipeline -> upgrade all project materials to URP

### My model is pink in the game, wtf
It's either missing materials or the shader for the materials is not URP. Make sure all the textures and materials used are part of the asset bundle and make sure all materials are using Universal Render Pipeline / Lit shader.

### My turrets are not touching the model, wtf
Turret base will spawn exactly where the center of the placeholder object is so it may be a scale or rotation issue

### My weapons are not loaded as I have it set up in the prefab or my weapon sounds are not loading, wtf
Make sure your weapon/component objects are unpacked in your ship prefab and that any shared sound fx is not in any asset bundle.

### My preview image is not showing up, wtf
The image must be in the same folder as the asset bundle and be named the same with "preview-" prefix. So if your ship asset bundle is called "eaglefive", then your preview image must be "preview-eaglefive.png" and be in the same folder as "eaglefive" assetbundle, which should be in C:\Users\[YOURNAME]\AppData\LocalLow\SpaceOwl Games\BattleGroupVR\customassets\eaglefive\

### My shield arcs are tiny/huge, wtf
Be sure to set the ship's size XYZ in the ShipStats root object, this is used to determine the shield bubble around the ship as well as a few other things.

# Join the Discord
Modding support: https://discord.gg/4aCZ56W