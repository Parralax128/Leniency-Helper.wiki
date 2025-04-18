### General info
Protects wavedashes and ultra-jumps from turning into walljumps off platforms' edges.

### Purpose
Potential edge walljumping reduces leniency for imprecisely setupped wavedashes and ultras.

### Settings
<ins>Allow spiked floor</ins> - allows wavedashes and jumps off edges even if there are spikes on the ground.

### Implementation
The tweak cancels corner correction for diagonal dashes, which is the main cause of the issue in a context of wavedashes.  
Walljumps are interrupted to perform a wavedash or a jump when both conditions are fulfilled:
- ground is detected within a distance player can cover in 2 frames
- there are no spikes on the ground or <ins>Allow spiked floor</ins> is enabled

The converted walljump recieves an ultraboost if possible, via `OnCollideV` method call, additionally the dash is refilled if it would be possible on ground. After the wavedash or jump the player is additionally moved up on a level of the detected floor.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/CornerWaveLeniency.cs)