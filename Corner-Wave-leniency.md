### General info
Makes walljumps off corners turn into wavedashes or jumps.

### Purpose
Accidental walljumping off corners quite often is an issue for variable wavedashes and ultras.

### Settings
<ins>Allow spiked floor</ins> - allows performing wavedashes and jumps off corners even if there are spikes on top of the block.

### Implementation
Firstly, the tweak cancels corner correction for diagonal dashes, which is the cause of often accidental corner walljumps. Then the tweak modifies `WallJump` method in order to perform wavedash/jump instead of walljump if floor is detected in range less than a distance player can cover in 2 frames
and if <ins>Allow spiked floor</ins> is enabled or there are no spikes on top of the floor detected. Additionally, before the wavedash or jump `OnCollideV` is called to gain an ultra boost if possible. A dash is also refilled unless `dashRefillCooldownTimer` is greater than 0 or ground refills are disabled on a level. After the wavedash or jump the player is additionally moved up on a level of the detected floor.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/CornerWaveLeniency.cs)