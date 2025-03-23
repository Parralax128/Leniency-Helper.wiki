### General info
Moves player 4px away from dreamblock on exit, non-reliant on player speed, so player cannot die from spikes but can wallbounce of the dreamblock.

### Purpose
Buffered vertical dashes on dreamblock exit can be inconsistent.

### Settings
_**Reset dash cooldown**_ - resets dash cooldown on dreamblock exit to make buffered dashes out of short dreamblocks consistent.

### Implementation
The tweak modifies `DreamDashUpdate` method, so " `dreamDashCanEndTimer` is greater or equal to 0" check always returns _false_ making dreamblock exit earlier than the 6th frame after entering `DreamDash` state possible. Then the tweak sets player `dashCooldownTimer` if `DreamDashUpdate` returns 0, if appropriate setting is enabled (return 0 means entering `Normal` state). After the `DreamDashEnd` the tweak searches for a dreamblock in range of the distance player can cover in 2 frames. If a dreamblock was found, the player is moved 4px away from it.

[Source code link](dreamDashCanEndTimer)