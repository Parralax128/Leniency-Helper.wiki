### General info
Makes jump timing for dashbounces customizable.

### Purpose
Dashbounces have a 2 frame a timing by default, which is quite tight. Extending can make them more consistent and usable in easier maps. Alternatively, reducing their timing to 0 prevents accidental dashbounces.

### Settings
- <ins>Timing</ins> - the dash frame window, 0.05s (3f) by default
- <ins>Count time in frames</ins>

### Implementation
Basically, dashbounce timing is a gap between `varJumpTime` (which grants constant speed during jumps) and dash duration. The tweak introduces a `dashbounce timer` on wallbounces for <ins>Timing</ins>, which sets a `canDashbounce` variable to _true_ on `DashBegin` while it counts down, and to _false_ otherwise. Both reset the `dashbounce timer` afterwards.

On `DashEnd`, tweak performs a `canDashbounce` check, granting 0.05s of `varJumpTimer` on success and 0 on failure and resetting the canDashbounce afterwards.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/CustomDashbounceTiming.cs)