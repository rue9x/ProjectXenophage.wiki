## Animation Array Functions ## 
 | function       | arg1 | arg2 | description |
 |----------------|------|-------|------------|
 | xsetAnimationFirstFrame| mob slice | integer | Set the first animation frame of the slice.
 | xsetAnimationLastFrame| mob slice | integer | Set the last animation frame of the slice.
 | xsetAnimationSpeed| mob slice | integer | Set the animation speed of the slice.
 | xsetCurrentFrame| mob slice | integer | Set the current animation frame of the slice.
 | xsetIdleAnimationFirstFrame| mob slice | integer | Set the slices idling animation first frame.
 | xsetIdleAnimationLastFrame| mob slice | integer | Set the slices idling animation last frame.
 | xsetCrouchAnimationFirstFrame| mob slice | integer |  Sets the crouch animation first frame of the slice.
 | xsetCrouchAnimationLastFrame| mob slice | integer | Sets the crouch animation last frame of the slice.
 | xsetRunAnimationFirstFrame| mob slice | integer |  Set the slices running animation first frame.
 | xsetRunAnimationLastFrame| mob slice | integer | Set the slices running animation last frame.
 | xsetJumpAnimationFirstFrame| mob slice | integer | Sets the slices jumping animation first frame.
 | xsetJumpAnimationLastFrame| mob slice | integer | Sets the slices jumping animation last frame.
 | xsetFallAnimationFirstFrame| mob slice | integer | Set the slices fall animation first frame.
 | xsetFallAnimationLastFrame| mob slice | integer | Set the slices fall animation last frame.
 | xsetShootAnimationFirstFrame| mob slice | integer |  Set the slices shooting animation first frame.
 | xsetShootAnimationLastFrame| mob slice | integer | Set the slices shooting animation last frame.
 | xgetAnimationFirstFrame| mob slice | | Return the current animation first frame.
 | xgetAnimationLastFrame| mob slice | |  Return the current animation last frame.
 | xgetAnimationSpeed| mob slice | | Return the current animation speed.
 | xgetCrouchAnimationFirstFrame| mob slice | | Return the slices crouch animation first frame.
 | xgetCrouchAnimationLastFrame| mob slice | | Return the slices crouch animation last frame.
 | xgetFallAnimationFirstFrame| mob slice | | Return the slices falling animation first frame.
 | xgetFallAnimationLastFrame| mob slice | | Return the slices falling animation last frame.
 | xgetJumpAnimationFirstFrame| mob slice | | Return the slices jump animation first frame.
 | xgetJumpAnimationLastFrame| mob slice | | Return the slices jump animation last frame.
 | xgetIdleAnimationFirstFrame| mob slice | | Return the slices idle animation first frame.
 | xgetIdleAnimationLastFrame| mob slice | | Return the slices idle animation last frame.
 | xgetRunAnimationFirstFrame| mob slice | | Return the slices run animation first frame.
 | xgetRunAnimationLastFrame| mob slice | | Return the slices run animation last frame.
 | xgetShootAnimationFirstFrame| mob slice | | Return the slices shoot animation first frame.
 | xgetShootAnimationLastFrame| mob slice | | Return the slices shoot animation last frame.


## Mob State Array Functions
 | function       | arg1 | arg2 | description |
 |----------------|------|-------|------------|
 | xsetActionState| mob slice | integer | unused.
 | xsetcrouching| mob slice | integer | Sets if the slice is crouching or not. 1 if yes, 0 if no.
 | xsetCurrentDirection| mob slice | integer | Sets the current facing direction of the slice. See [directions](https://github.com/rue9x/ProjectXenophage/wiki/Directions-Reference).
 | xsetCurrentHorizontalSpeed| mob slice | integer | (Unused?) Set the current horizontal speed of the slice. 
 | xsetCurrentJumpHangtime| mob slice | integer | Set the current jump hangtime of the slice.
 | xsetCurrentVelocity| mob slice | integer | Set the current velocity of the slice.
 | xsetfalling| mob slice | integer | Set if the slice is falling or not. 1 for yes, 0 for no.
 | xsetFallSpeed| mob slice | integer | Set the slices falling speed (effectively, gravity).
 | xsetHangtimeTiming| mob slice | integer | unused.
 | xsetidle| mob slice | integer | Set if a slice is idling or not. 1 if yes, 0 if no.
 | xsetImagePaletteNumber| mob slice | integer | Set the slices image palette number (does NOT change the actual palette, just used for reference).
 | xsetjumping| mob slice | integer | Set if the slice is considered to be jumping or not. 1 if yes, 0 if no.
 | xsetJumpSpeed| mob slice | integer | Set the slices jumping speed/power. 
 | xsetMaxJumpHangtime| mob slice | integer | Set the maximum jump hangtime of the slice.
 | xsetrunning| mob slice | integer | Set if the slice is considered to be running or not. 1 for yes, 0 if no.
 | xsetRunSpeed| mob slice | integer | Set the slices running speed (horizontal movement speed). 
 | xsetshooting| mob slice | integer | Set if the slice is considered to be shooting or not. 1 if yes, 0 if no.
 | xsetShootSpeed| mob slice | integer | Set the shooting speed (time between shots) of the slice.
 | xgetActionState| mob slice | | unused.
 | xgetCurrentDirection| mob slice | | Returns the current facing direction of the slice (see [directions](https://github.com/rue9x/ProjectXenophage/wiki/Directions-Reference))
 | xgetCurrentFrame| mob slice | | Return the current animation frame.
 | xgetCurrentHorizontalSpeed| mob slice | | Return the current horizontal movement speed.
 | xgetCurrentJumpHangtime| mob slice | | Return the current horizontal hangtime. 
 | xgetCurrentVelocity| mob slice | | Return the current velocity.
 | xgetFallSpeed| mob slice | | Return the slices falling speed (effectively, gravity)
 | xgetHangtimeTiming| mob slice | | unused.
 | xgetImagePaletteNumber| mob slice | | Return the slices image palette number (NOT THE CURRENT PALETTE, A STORED ONE).
 | xgetJumpSpeed| mob slice | | Return the slices jump speed (how hard and far it jumps)
 | xgetMaxJumpHangtime| mob slice | | Return the slices max jump hangtime, how long it lingers in the air before falling.
 | xgetRunSpeed| mob slice | | Return the slices run speed, how fast it moves left and right.
 | xgetShootSpeed| mob slice | | Return the slices current shooting speed (time in between shots)
 | xiscrouching | mob slice | | Returns if the slice is considered to be crouching. 1 if yes, 0 if no.
 | xisfalling | mob slice | | Returns if the slice is considered to be falling. 1 if yes, 0 if no.
 | xisidle | mob slice |  | Returns if the slice is considered to be idle. 1 if yes, 0 if no.
 | xisjumping | mob slice | | Returns if the slice is considered to be jumping. 1 if yes, 0 if no.
 | xisrunning | mob slice | | Returns if the slice is considered to be running. 1 if yes, 0 if no.
 | xisshooting | mob slice | | Returns if the slice is considered to be shooting. 1 if yes, 0 if no.

## Bullet State Array Functions ## 

 | function       | arg1 | arg2 | description |
 |----------------|------|-------|------------|
 | xgetTTL | mob slice | | Returns how much longer a shot has to exist before it is deleted (i.e, its TTL (time to live)).
 | xsetTTL | mob slice |  integer | Sets a shot objects TTL (time to live).