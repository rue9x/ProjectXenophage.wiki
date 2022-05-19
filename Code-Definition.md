|Function|args|Description|
|--------|---------|------|
|wall at pixel|x, y| Returns if there is a door at pixel X/Y. 0 if there is not.
|door at pixel|x, y| Returns the door ID at pixel X/Y. -1 if there is not (as to not confuse with door 0).
|zone at pixel|x, y, count| Returns the zone at the pixel X/Y. Returns 0 if there isn't one. If you use the optional argument 'count', it will only look for the specific zone ID.

## Tick Event
|Function|args|Description|
|--------|---------|------|
|updateCamera| | Recenters the camera on where it is supposed to be centered. (Currently, on the player. May change later.)
|checkShotTTL| | Goes through each shot object and reduces their TTL by 1, and then attempts to clean up shots that should no longer exist.
|check_keys| | Checks for user input and calls appropriate functions from there.
|check_debug_keys| | Checks for debug keys (shift+key) and displays debug info.
|fallPlayer| | Attempts to make the player fall if the conditions are correct (not on the ground, not jumping, etc).
|handlePlayerJump | | Attempts to make the player jump (state is set to jumping, not falling, etc).
|prepPlayerAnimations | | Prepares the appropriate animations for the player prior to the draw event based on the current state.
|checkForDoor| |Checks the player's colliders for doors and uses them if possible.

## Draw Event
|Function|args|Description|
|--------|---------|------|
|tickframecount| |Updates the frame counter by 1. Called once per draw tick. Will reset to 0 after 2147483640 ticks.

### Draw Utilitarian Functions
|Function|args|Description|
|--------|---------|------|
|get_anim_frame|first, last, speed| Retrieves the appropriate animation frame based on the first frame in an animation set, the last frame, and the speed of the animation, based off of math from the frame counter.


## Other Functions
|Function|args|Description|
|--------|---------|------|
|placePlayerAtHero| | Places the player mob slice on top of the OHR Hero (leader). Useful for quickly relocating the player.
|sliceOnDoor|slice, useparent| For a given slice, returns the door id it overlaps. Returns 0 if not on a door. If you pass useparent as true, it will consider the parent's x/y.
|sliceOnCollision|slice, useparent| For a given slice, returns if it is on collision. Returns 0 not. If you pass useparent as true, it will consider the parent's x/y.
|sliceOnSlope|slice, useparent| For a given slice, returns if it is on collision. Returns 0 not. If you pass useparent as true, it will consider the parent's x/y.

