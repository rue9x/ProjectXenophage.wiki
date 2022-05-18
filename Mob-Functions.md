|Function|Args|Description|
|--------|----|-----------|
|createMob|idle_frame1, idle_frame2, run_frame1, run_frame2, jump_frame1, jump_frame2, fall_frame1, fall_frame2, pal, ani_speed| Arguments are all optional. Creates a new mobile with the provided data. Returns the slice that the data is contained in. 
|createPlayer||Creates the player mob with specific start values and returns the slice number.
|initateMobs||Initiates the mob handler on the map. This is always NPC 0, and is always used to keep track of what mobs exist.
|initiateShots||Initiates the shot handler on the map. This is always NPC 0, and is always used to keep track of what shots exist.
|createMobCollider|mob slice|Creates 5 box slices on the mob slice, on the top, right, bottom, left, and slightly above the bottom middle for collision checking purposes. Returns the final slice created.
|getCollider|mob slice, direction|Given a direction, returns the appropriate mob collider slice handle. See [directions](https://github.com/rue9x/ProjectXenophage/wiki/Directions-Reference) 
