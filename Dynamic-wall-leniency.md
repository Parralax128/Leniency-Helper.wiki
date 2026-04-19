### General info
Extends walljump, climbjump or wallbounce range depending on movement speed.

### Purpose
Constant corner correction range makes associated high speed moves exceptionally difficult to time without proper setups, thus limiting mappers and resulting in unexpected tight timings. This tweak dynamically adjusts said timings, matching them with similar normal speed moves.

### Settings
<ins>Wall leniency timing</ins> - how  much time player has to spend in order to cover the walljump range

### Implementation
The tweak only provides a public `int` function for calculating the wall leniency range. The function is used by [another tweak](https://github.com/Parralax128/Leniency-Helper/wiki/Ice-wall-increase-wall-leniency) related to wall leniency modifications.  
The function itself calculates the wall leniency like this: `max(originalValue, speed * time)` where `time` is just <ins>Wall leniency timing</ins> and `speed` is the player `Speed`, or, alternatively `beforeDashSpeed` under the conditions of being greater than `Speed` and player being dash attacking.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/DynamicWallLeniency.cs)