### General info
Makes jump timing for dashbounces customizable.

### Purpose
Dashbounces have a 2 frame a timing by default, which is quite tight. Extending can make them more consistent and usable in easier maps. Alternatively reducing their timing to 0 prevents accidental dashbounces.

### Settings
- <ins>Timing</ins> - the dash frame window, 0.05s (3f) by default
- <ins>Count time in frames</ins> - 

### Implementation
Basically, dashbounce timing is a difference between `varJumpTime` (which grants constant speed during the jump) given on wallbounces and dash time. The tweak runs `dashbounce timer` on wallbounces for <ins>Timing</ins> + dash time (0.2s). If the timer is greater the 0 by the end of the dash, `varJumpTimer` is set to 0.05s (grants default dashbounce height). If <ins>Timing</ins> is less than default 0.05s, `varJumpTimer` is set to it on wallbounce.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/CustomDashbounceTiming.cs)