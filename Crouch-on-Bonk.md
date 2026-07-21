### General info
Forces player to crouch when hitting the ceiling.

### Purpose
Removes accidental speed losses caused by hitting the ceiling.

### Implementation
The tweaks modifies the `OnCollideV` method to set `Ducking` to _true_ if the player's velocity is directed upwards.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/CrouchOnBonk.cs)