This is just a simple list of the state of various functionality.

## Doesn't Work at All
### Options
  * Sensitivity Slider
  * Show Grid - Should be implemented, but I've currently busted it with some changes I've made to options.
  * Invert Cam Control - Should be implemented, but I've currently busted it with some changes I've made to options.
* Placement - Duplicate (long press of A)

## Needs More Work
### Object Movement
  * Lock Cam (right stick for rotation is locked, but left stick still moves camera with item).
  * Bottom Row Buttons (Options/Object Menu/Quick Menu) toggle pressed state when A is pressed
  * Ground Tracking - When enabled, need to add some logic to prevent the position jumping if you pass through a floor.
### Object Selection
  * Item Previews need to have a transparent/solid color background, not a skybox background.
  * Need to actually sort the items into their respective categories. (requires items to be tagged to actually work, but I can implement it on my end).
  * Have a small perf issue with lots of items in a single category.  Potentially virtualize the list?  Or is it just with the way I'm loading all the assets up front?
  * UI Sound only plays when changing categories if that category has items.
### Options
  * Needs UI selection sound when changing selected item, and when toggling values.
  * Show Grid - Needs to be updated to display all the time, regardless of whether or not you have an object.  Currently it only shows up if you've got an object you're moving.
* Object Edit
  * List doesn't scroll
  * Two general sections show up for most items?
