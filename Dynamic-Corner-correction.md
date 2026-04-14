### General info
Extends corner correction range depending on player speed.

### Purpose
Fixed corner correction range makes dashes on high speed become pesky timings, limiting the range of possible moves for mappers. The tweak allows to make high-speed dash tech like wallbounces or supers while keeping them reasonably lenient.

### Settings
- <ins>Floor correction timing</ins> - time player must spend to cover the floor corner correction range (player is moved vertically)
- <ins>Wall correction timing</ins> - the same but for the wall corner correction range (player is moved horizontally)

### Implementation
The tweak hooks into player `OnCollideH` and `OnCollideV` methods, replacing vanilla corner correction with one calculated by the tweak using current player speed and the `beforeDashSpeed` choosing the maximal one.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/DynamicCornerCorrection.cs)