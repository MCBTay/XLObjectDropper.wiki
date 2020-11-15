A menu that pops up and allows you to edit various properties of the object, depending on that what that object is.  Here's a list of all the potential properties that are able to be edited.  All properties should be able to be saved and loaded, as well.

#### General
* Hide In Replays - When enabled, the object will not show in replays.
#### Styles
* For objects created using `XLObjectDropper.SpawnableScripts.dll`, there are ways to provide multiple styles (or variations) of an object.  Those variations will be listed here.
#### Grindables
* Enable Grindables - Allows you to enable or disable any GameObjects on the `Grindable` layer for a particular object.
* Enable Coping - Allows you to enable or disable any GameObjects on the `Coping` layer for a particular object.
#### Lights
* Enabled - Enable or disable the light.
* Intensity - Change the brightness of the light, value is in Ev100.
* Range - Allows you to change the range of the light, value is in meters.
* Angle - Allows you to change the angle of spot lights.  Disabled for other types.
* Color - Red, green, and blue sliders to change the color of the light.
#### Animator
* Poses - For animated characters, allows you to change the pose of the avatar.
#### Color Tint
* Allows you to "tint" the `_BaseColor` of a mesh.