### General info
Makes jump timing for dashbounces customizable.

### Purpose
Dashbounces have 2 frame timing by default, which is quite tight timing. Extending it can make it more consistent and useable in easier maps, as well as setting the timing to 0 to prevent accidental dashbounces.

### Setting
- <ins>Timing</ins>
- <ins>Count time in frames</ins>

### Implementation
Basically, dashbounce timing is a difference between `varJumpTime` (which grants constant speed during the jump) given on wallbounces and dash time. The tweak runs `dashbounce timer` on wallbounces for <ins>Timing</ins> + dash time (0.2s). If the timer is greater the 0 by the end of the dash, `varJumpTimer` is set to 0.05s (grants default dashbounce height). If <ins>Timing</ins> is less than default 0.05s, `varJumpTimer` is set to it on wallbounce.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/CustomDashbounceTiming.cs)