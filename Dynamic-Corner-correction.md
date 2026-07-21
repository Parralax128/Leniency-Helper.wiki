### General info
Extends corner correction range depending on movement speed.

### Purpose
Constant corner correction range makes associated high speed moves exceptionally difficult to time without proper setups, thus limiting mappers and resulting in unexpected tight timings. This tweak dynamically adjusts said timings, matching them with similar normal speed moves.

### Settings
- <ins>Floor correction timing</ins> - how much time player has to spend in order to cover corner correction range for floors (works when player is moving vertically)
- <ins>Wall correction timing</ins> - same but for walls (works when player is moving horizontally)

### Implementation
The tweak hooks into player `OnCollideH` and `OnCollideV` methods, replacing vanilla corner correction with one calculated by the tweak, based of maximum between current player speed and the `beforeDashSpeed`. The corner correction formula effectively becomes `max(originalValue, speed * time)`, where `time` is simply the timing from appropriate setting, and `speed` is current player `Speed` or `beforeDashSpeed` under a couple of conditions:  
- it is greater than the current `Speed` on current axis
- player is dashing (its `State` is 2, 4 or 5)

Diagonal dashes bypass this hook.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/DynamicCornerCorrection.cs)