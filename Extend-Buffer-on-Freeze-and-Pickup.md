### General info
Extends inputs' buffer timers on frame freeze (by freeze time) and on pick up (by pickup duration).

### Purpose
While dash freeze can be considered a leniency mechanic (as it provides additional time for redirects), freezeframes associated with in-game entities (refills, bumpers) and pickup animations serve mostly aestetical purposes. If these happen at unexpected timings, they could consume buffer windows, thus making buffer-reliant moves unnecessary tight. This tweak bypasses this behaviour.

From the point of in-game timers, this tweak performs similarly to freezeframeless exvar option, thus it serves as an alternative that doesn't affect input density.

### Settings
- <ins>Extend buffer on Freeze</ins> - whether buffers bypass freezeframes
- <ins>Extend buffer on Pickup</ins> - whether buffers bypass pickup animations

### Implementation
_wip_

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/ExtendBufferOnFreezeAndPickup.cs)