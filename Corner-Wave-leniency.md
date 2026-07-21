### General info
Protects wavedashes and ultra-jumps from turning into walljumps off platforms' edges.

### Purpose
Potential edge walljumping reduces leniency for imprecisely setupped wavedashes and ultras.

### Implementation
The tweak cancels corner correction for diagonal dashes, which is the main cause of the issue in a context of wavedashes.  
When a walljump is performed, player is moved onto the closest corner to check whether they are able to refill their dash via built-in check in `orig_Update` method. After the check player is returned to the original position and a wave dash / jump is performed in case the dash was refillable.
The converted walljump recieves an ultraboost if possible, additionally the dash is refilled if `dashRefillCooldownTimer` isn't greater than _0_.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/CornerWaveLeniency.cs)