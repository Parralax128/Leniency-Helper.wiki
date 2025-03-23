### General info
Forces block triggering on climbjumps and while flying up or dashing.

### Purpose
There are unfavorable cases related to block triggering:
- Upward momentum cancels block triggering
- Block triggering don't happen during the dash
- Buffered climbjumps can be performed on 3px distance from the block which often cancels block triggering

All of those are often unintended by mappers.

### Settings
- <ins>Climbtrigger on Dash</ins> - allows block triggering during the dash
- <ins>Instant upward climb-activation</ins> - allows block triggering while flying up

### Implementation
The tweak uses its own variable called `safeClimbtriggerDir` to define player `climbTriggerDir` (which represents left as -1, right as 1 and none as 0). `safeClimbtriggerDir` is set to vanilla `climbTriggerDir` when `ClimbTrigger` method is called, but it is also set to player `Facing` on climbjumps, `NormalUpdate` (if <ins>Instant upward climb-activation</ins> setting is enabled) and `DashUpdate` (if <ins>Climbtrigger on Dash</ins> setting is enabled). Then the tweak changes several methods that are used to check if the player is grabbing a `Solid`, so the methods act as if player was grabbing the `Solid` in case the solid is in wall jump check range and `safeClimbtriggerDir` is directed into the solid.

_P.S. Different solid use different methods to check if the player is grabbing them, so, unfortunately, the tweak isn't gonna work with custom-coded solids that don't use vanilla check methods._ 

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/BufferableClimbtrigger.cs)