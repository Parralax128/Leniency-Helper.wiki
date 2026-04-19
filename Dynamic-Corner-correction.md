### General info
Extends corner correction range depending on movement speed.

### Purpose
Constant corner correction range makes associated high speed moves exceptionally difficult to time without proper setups, thus limiting mappers and/or resulting in unexpected tight timings. This tweak dynamically adjusts said timings, matching them with similar normal speed moves.

### Settings
- <ins>Floor correction timing</ins> - time player must spend to cover the floor corner correction range (player is moved vertically)
- <ins>Wall correction timing</ins> - the same but for the wall corner correction range (player is moved horizontally)

### Implementation
The tweak hooks into player `OnCollideH` and `OnCollideV` methods, replacing vanilla corner correction with one calculated by the tweak using current player speed and the `beforeDashSpeed` choosing the maximal one.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/DynamicCornerCorrection.cs)