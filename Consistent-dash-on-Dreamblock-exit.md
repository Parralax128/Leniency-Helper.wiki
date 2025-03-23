### General info
Moves player 4px away from dreamblock on exit, non-reliant on player speed, so player cannot die from spikes but can wallbounce of the dreamblock.

### Purpose
Buffered vertical dashes on dreamblock exit can be inconsistent.

### Settings
_**Reset dash cooldown**_ - resets dash cooldown on dreamblock exit to make buffered dashes out of short dreamblocks consistent.

### Implementation
The tweak modifies `DreamDashUpdate` method, so "`dreamDashCanEndTimer` is greater or equal to 0" check always returns _false_ making dreamblock exit earlier than the 6th frame after entering `DreamDash` state possible. Then `dashCooldownTimer` is set to 0 if `DreamDashUpdate` returns 0 (entering `Normal` state) and appropriate setting is enabled. After the `DreamDashEnd` the tweak searches for a dreamblock in range of the distance player can cover in 2 frames. If a dreamblock was found, the player is moved 4px away from it.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/9edecf9622c163b41ee74ead0b997261b1313c7b/Source/Tweaks/ConsistentDashOnDBlockExit.cs)