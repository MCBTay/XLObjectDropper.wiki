This is just a simple list of the state of various functionality.

## Doesn't Work at All
### Options
* Sensitivity Slider
### Placement
* Duplicate (long press of A)

## Needs More Work
### Object Movement
  * Lock Cam (right stick for rotation is locked, but left stick still moves camera with item).
  * Ground Tracking - When enabled, need to add some logic to prevent the position jumping if you pass through a floor.
  * When selecting an item, the item jumps to the transform, instead we should jump the transform to the item.
  * With selection being based on the camera, zooming out can unhighlight an item.  Update selection raycasting to be shot from the movement controller's transform instead of the camera.
### Object Selection
  * Item Previews need to have a transparent/solid color background, not a skybox background.
  * Have a small perf issue with lots of items in a single category.  Potentially virtualize the list?  Or is it just with the way I'm loading all the assets up front?
### Options
  * Needs UI selection sound when changing selected item, and when toggling values.
### Object Edit
  * List doesn't scroll
  * Two general sections show up for most items?
