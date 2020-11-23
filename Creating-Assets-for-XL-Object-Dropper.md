XL Object Dropper supports custom spawnables, to create your custom spawnables a few things will be required:



*   A `Unity 2019.3.15f1` project (Get unity [here](https://unity3d.com/get-unity/download/archive))
*   The Unity Asset Bundle Browser 
*   A Prefab GameObject of your asset (Learn how to create prefab GameObjects [here](https://docs.unity3d.com/2019.3/Documentation/Manual/CreatingPrefabs.html))
*   `XLObjectDropper.SpawnableScripts.dll` should be imported but is not required

Before creating the spawnable asset, there are a few requirements for your prefab GameObject:



*   **Location must be equal to 0**

[![Position = 0,0,0](https://i.imgur.com/BCIkOPP.png "Position = 0,0,0")](https://i.imgur.com/BCIkOPP.png "Position = 0,0,0")

*   **Rotation on all axes must be equal to 0**

[![Rotation = 0,0,0](https://i.imgur.com/AO2PYbd.png "Rotation = 0,0,0")](https://i.imgur.com/AO2PYbd.png "Rotation = 0,0,0")

*   **Scale on all axes must be equal to 1**

[![Scale = 1,1,1](https://i.imgur.com/af87wb1.png "Scale = 1,1,1")](https://i.imgur.com/af87wb1.png "Scale = 1,1,1")

At this point you can add your `XLObjectDropper.SpawnableScripts`  by pressing on `add component` and typing in `XL` and clicking on your desired script. (Learn how to use these scripts [here](https://github.com/SqueegeeDino/XLObjectDropper/wiki/XLObjectDropper.SpawnableScripts.dll)) 

[![Add XLObjectDropper.SpawnableScripts.dll](https://i.imgur.com/OA58kOp.png "Add `XLObjectDropper.SpawnableScripts.dll`")](https://i.imgur.com/OA58kOp.png "Add `XLObjectDropper.SpawnableScripts.dll`")

At this point your object is ready to be exported, begin by opening the `AssetBundle Browser`. Start by opening `AssetBundle Browser`.

[![Open AssetBundle Browser](https://i.imgur.com/d96C8qe.png "Open AssetBundle Browser")](https://i.imgur.com/d96C8qe.png "Open AssetBundle Browser")

Begin by navigating to the `Configure` window in the `AssetBundle Browser`, at which point you can drag your prefab GameObject into the `Configure` window.

[![Drag Your GameObject into AssetBundle Browser](https://i.imgur.com/sL025vt.png "Drag Your GameObject into AssetBundle Browser")](https://i.imgur.com/sL025vt.png "Drag Your GameObject into AssetBundle Browser")

Once you have dragged your prefab GameObject into the `Configure` section, navigate to the `Build` tab, confirm you have the same settings and press `build`.

[![Build your AssetBundle](https://i.imgur.com/v8bJubZ.png "Build your AssetBundle")](https://i.imgur.com/v8bJubZ.png "Build your AssetBundle")

The build may take a while depending on your computer and what your prefab GameObject is. Once the build has finished open your file explorer  and navigate to `Your unity projcet location\Assetbundles\StandaloneWindows\`

[![Locate Exported Bundle](https://i.imgur.com/YcIs0fN.png "Locate Exported Bundle")](https://i.imgur.com/YcIs0fN.png "Locate Exported Bundle")

Copy the file with your package name on it and drag it into

`C:\Users\Your Username\Documents\SkaterXL\XLObjectDropper\Asset Packs`

Once all this is done you may open `SkaterXL` open object dropper and your Item will be spawnable.
