XLObjectDropper.SpawnableScripts.dll is an assembly that contains a few scripts for Asset Creators to get the most out of creating assets for XL Object Dropper.  These script names are all prefixed with `XL` such that they're easier to find in the Unity Editor.

Here are some details about each script:
* **XLCategoryController.cs**
  * Use this script to categorize your assets on the menu.  By default, objects will go into the "Other" category.  However, if you attach this script to your prefab, you two fields you can set:
    * **MenuText** - This field allows you to have a more user friendly name in the menu without having to rename your objects in your Unity Project.
    * **Type** - This is an enumerated list that matches the categories you see in the Object Selection window.  Use this to dictate which category your object should appear in.
* **XLStyleGroupController.cs** - 
* **XLStyleController.cs** - 