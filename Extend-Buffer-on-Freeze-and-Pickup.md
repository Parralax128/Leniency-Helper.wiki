### General info
Extends inputs' buffer timers on frame freeze (by freeze time) and on pick up (by pickup duration).

### Purpose
While dash freeze can be considered a leniency mechanic (as it provides additional time for redirects), freezeframes associated with in-game entities (refills, bumpers) and pickup animations serve mostly aestetical purposes. If these happen at unexpected timings, they could consume buffer windows, thus making buffer-reliant moves unnecessary tight. This tweak bypasses this behaviour.

From the point of in-game timers, this tweak performs similarly to freezeframeless exvar option, thus it serves as an alternative that doesn't affect input density.

### Settings
- <ins>Extend buffer on Freeze</ins> - whether buffers bypass freezeframes
- <ins>Extend buffer on Pickup</ins> - whether buffers bypass pickup animations

### Implementation
The tweak separates pickup logic from the freezing logic.  
It hooks `Celeste.Freeze` method to add the freeze time to the inputs' buffer counters (unless they are zero).  
To account for pickups, the tweak hooks into the player's `PickupCoroutine` to track the exact pickup delay applied. Then, on each update, the tweak checks for the first frame of `StPickup` to start a timer for aforementioned pickup delay.
While in `StPickup`, pressed inputs' buffer counters are extended by the pickup timer left.  
Extended inputs get their corresponding boolean switches flipped so they are not extended multiple times. The switches are reset at the first frame of `StPickup`.
  
TLDR: all inputs pressed during the pickup animation are extended until the end of pickup animation.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/ExtendBufferOnFreezeAndPickup.cs)