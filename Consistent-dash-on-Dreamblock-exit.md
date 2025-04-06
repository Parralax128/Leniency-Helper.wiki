### General info
Sets player's position to the 4th pixel from a dreamblock on its exit and resets the dash cooldown if required.

### Purpose
Buffered vertical dashes out of dreamblocks have a variable horizontal position, which can be undesired by a mapper because it ruins some setups, especially in a context of dream-wallbounces. 

### Settings
<ins>Reset dash cooldown</ins> - allows instant dashing on dreamblock exit

### Implementation
The tweak modifies `DreamDashUpdate` method, forcing the _false_ response from the `dreamDashCanEndTimer` >= 0 check, thus allowing a dreamblock exit during the first 6 frames of a dreamdash. When `DreamDashUpdate` returns 0, the tweak sets `dashCooldownTimer` to 0, unless the appropriate setting is disabled. When `DreamDashEnd` happens, the tweak looks for nearby dreamblocks within a distance player can cover in 2 frames, moving the player 4 pixels away from the dreamblock if succeeded.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/ConsistentDashOnDBlockExit.cs)