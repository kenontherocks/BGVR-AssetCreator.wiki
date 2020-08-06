# Getting Setup
This is a super bare-bones instruction on how to create a custom ship, more documentation to come.

### 1) Download the BGVR-AssetsCreator.zip
https://github.com/kenontherocks/BGVR-AssetCreator/blob/master/BGVR-AssetCreator.zip

### 2) Download and install Unity 2019.3 or later
https://unity3d.com/get-unity/download/archive

### 3) Unzip the BGVR-AssetsCreator into a folder of your choice
### 4) Open the project in Unity

In the default project, there are two examples (munificent frigate and recusant destroyer from Star Wars) found under /prefabs. The goal of this scene is to set up ship models and input the information needed to then bundle them into a Unity Asset Bundle to be opened by BattleGroupVR.

# Setting Up Your First Ship
A ship is currently made up of a 3D model, a material that contains the textures, engine particle flares, placeholder objects for bridge and weapons/components, and a general information unity script for the ship's stats.

### 1) Download a model from somewhere
In these examples, I got them off SketchFab: https://sketchfab.com/3d-models/recusant-class-destroyer-bc9b60e91bfd4dc5bf73c86940c8ca8e
You will need to make sure the model format is in something Unity can accept, this is FBX, OBJ or 3DS usually.

### 2) Bring the model into Unity along with all of its textures
Unzip the model pack, and copy all the contents into the /workspace folder within the project, you can create a new folder there for this specific ship. Make sure the textures are copied as well.

### 3) Use one of the premade ships as a template
Go to /prefabs folder and duplicate one of the ships (CTRL+D) and rename it to your new ship. Then double-click on this new clone to open it up for editing.

### 4) Load your model into the new prefab
Drag your model file from /workspace/yournewship into the edit prefab scene, preferably at the bottom of the hierarchy in the root.

The prefab structure looks like this:
ROOT (yournewship) = this contains the ship stats script and all the colliders.
- body = container for your model, needs to be positioned, rotated and scaled to 0,0,0.
 - yourmodelgoeshere = drag your model into this location as a child of body
- bridgeplaceholder = this is a placeholder object to represent where the bridge will be attached
- engineflare = this is the parent object for the engine flares, this holds the audio clip and source for the engine noise
 - engineflares1 = there will be multiple flares here, see /default assets for stock flares
- weaponsetup = this is the parent object for holding all the component and weapon placeholders
 - turret1 = there will be multiple placeholder objects here, they all contain a place holder script to record what type of component this will be replaced with



