This page defines the functions used in Xenophage.hss. The way that this file works is mostly through the gameloop -- the room calls initalizeRoom, which them calls the gameloop, which then loops between tickEvent and drawEvent every frame. Lots of things happen on the tickEvent and the drawEvent. These things are defined below. Some of the functions used within these functions can also be found within the additional required script files, which are documented elsewhere on the wiki. 

## Utility Functions
|Function|args|Description|
|--------|---------|------|
|wall at pixel|x, y| Returns if there is a door at pixel X/Y. 0 if there is not.
|door at pixel|x, y| Returns the door ID at pixel X/Y. -1 if there is not (as to not confuse with door 0).
|zone at pixel|x, y, count| Returns the zone at the pixel X/Y. Returns 0 if there isn't one. If you use the optional argument 'count', it will only look for the specific zone ID.
|sliceOnDoor|slice, useparent| For a given slice, returns the door id it overlaps. Returns 0 if not on a door. If you pass useparent as true, it will consider the parent's x/y.
|sliceOnCollision|slice, useparent| For a given slice, returns if it is on collision. Returns 0 not. If you pass useparent as true, it will consider the parent's x/y.
|sliceIsOnSlope|slice, useparent| For a given slice, returns if it is on collision. Returns 0 not. If you pass useparent as true, it will consider the parent's x/y.

## Animation/Drawing Related
|Function|args|Description|
|--------|---------|------|
|tickframecount| |Updates the frame counter by 1. Called once per draw tick. Will reset to 0 after 2147483640 ticks.
|prepPlayerAnimations | | Prepares the appropriate animations for the player prior to the draw event based on the current state.
|get_anim_frame|first, last, speed| Retrieves the appropriate animation frame based on the first frame in an animation set, the last frame, and the speed of the animation, based off of math from the frame counter.
|updateCamera| | Recenters the camera on where it is supposed to be centered. (Currently, on the player. May change later.)

## Input Related
|Function|args|Description|
|--------|---------|------|
|check_keys| | Checks for user input and calls appropriate functions from there.
|check_debug_keys| | Checks for debug keys (shift+key) and displays debug info.

## Movement/Physics Functions
|Function|args|Description|
|--------|---------|------|
|placePlayerAtHero| | Places the player mob slice on top of the OHR Hero (leader). Useful for quickly relocating the player.
|launchPlayerJump| |Initiates the players jump (checks to see if it's possible to jump, then sets jump to true).
|movePlayer|direction, amount|Try to move the player in the specified direction (see [directions](https://github.com/rue9x/ProjectXenophage/wiki/Directions-Reference)). Amount is optional (defaults to 4), indicating how far to move in pixels per tick.
|checkSlopes| |Returns a slope offset (y coordinate) of how high or low to move the player if on a slope (zone 2).
|fallPlayer| | Attempts to make the player fall if the conditions are correct (not on the ground, not jumping, etc).
|handlePlayerJump | | Attempts to make the player jump (state is set to jumping, not falling, etc).
|checkForDoor| |Checks the player's colliders for doors and uses them if possible.

## Mouse Functions
|Function|args|Description|
|--------|---------|------|
|mouseSetup| |Initiates the mouse, once per game.
|curxorX| |Returns the dead center of the mouse cursor slice X (instead of the top left of the slice), good for a crosshair.
|curxory| |Returns the dead center of the mouse cursor slice Y (instead of the top left of the slice), good for a crosshair.
|activateCursor| | Changes the cursor slice palette to the "activate" color.
|activateCursor| | Changes the cursor slice palette to the "deactivate" color.
|interactAtMouse| |Attempts to use the NPC at the cursor position.


## Shot Related
|Function|args|Description|
|--------|---------|------|
|createShot|type|Type is currently optional (defaults to 0). Creates a new shot at the player position, moving in the the direction of the players 
cursor. Returns the slice handle of the shot.
|checkShotTTL| | Goes through each shot object and reduces their TTL by 1, and then attempts to clean up shots that should no longer exist.

## Initializations
|Function|args|Description|
|--------|---------|------|
|initalizeRoom| |Sets up the shots and mob handler NPCs, mouse, player slice, places the player slice at the hero position, and starts the game loop. Should be called in each room in the "onload".
