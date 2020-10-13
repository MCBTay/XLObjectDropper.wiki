`XLObjectDropper.SpawnableScripts.dll` is an assembly that contains a few scripts for asset creators to get the most out of creating assets for `XL Object Dropper`.  These script names are all prefixed with `XL` such that they're easier to find in the Unity Editor.  This assembly is loaded by `XL Object Dropper` at runtime, so no need to worry about delivering this script with your assets. 

**NOTE:** Use of these scripts is 100% optional and **not** required to put your assets into `XL Object Dropper`.  They simply just allow a little flexibility for creators to have some control over how their objects interact with the mod.

Here are some details about each script:
* `XLCategoryController.cs`
  * Use this script to categorize your assets on the menu.  By default, objects will go into the "Other" category.  However, if you attach this script to your prefab, you two fields you can set:
    * `MenuText` - This field allows you to have a more user friendly name in the menu without having to rename your objects in your Unity Project.
    * `Type` - This is an enumerated list that matches the categories you see in the `Object Selection Menu`.  Use this to dictate which category your object should appear in.
* `XLStyleGroupController.cs`
  * Use this script to tell XL Object Dropper that you have a group of items that you want to be considered as one item with several different "styles".  this is to be used in conjunction with `XLStyleController.cs`.  Create an empty game object, and attach this script to it.  Then you can set the following property:
    * `Objects` - This is a list of GameObjects that make up a "style group".  We expect that all of the items defined here will have `XLStyleController.cs` attached to them. **FINISH ME**
* `XLStyleController.cs`
  * Use this script to dictate if an item with multiple styles should be displayed in the `Object Selection Menu`, as well as user friendly names for the `Style` and `SubStyle`.  `Style` and `SubStyle` are both displayed in the `Object Edit Menu`.  If both are present, you will see `Style / SubStyle` as the name underneath the style.  If only `Style` is present, you will see `Style`.
    * `ShowInObjectSelection` - A toggle to indicate you want this item to display in the `Object Selection Menu`.  We're only expecting you to have one item with this set to `true` in each "style group".
    * `Style` - A user friendly name for the style of the object.
    * `SubStyle` - A user friendly name for the substyle of the object.  Not required.