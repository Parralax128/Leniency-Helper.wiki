### General info
Sets player's position to the 4th pixel from a dreamblock on its exit and resets player dash cooldown if required.

### Purpose
Buffered vertical dashes out of dreamblocks have variable horizontal position, which can be undesired by a mapper because it ruins some setups, especially in a context of dream-wallbounces. 
 
### Settings
<ins>Reset dash cooldown</ins> - allows instant dashing on dreamblock exit

### Implementation
The tweak modifies `DreamDashUpdate` method, forcing the _false_ response from the `dreamDashCanEndTimer` >= 0 check, thus allowing a dreamblock exit during the first 6 frames of a dreamdash. Then `dashCooldownTimer` is set to 0 on `DreamDashUpdate` returning 0 (entering `Normal` state) and appropriate setting is enabled. After the `DreamDashEnd` the tweak searches for a dreamblock in range of the distance player can cover in 2 frames. If a dreamblock was found, the player is moved 4px away from it.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/ConsistentDashOnDBlockExit.cs)