### General info
Allows grounded ultras to return their vertical speed in mid-air.

### Purpose
Being too low at the start of the ultra can make it accidentally transform to the grounded ultra. The tweaks allows to revert such gultras.

### Implementation
Firstly, the tweak modifies the `OnCollideV` and `DashCoroutine` methods in order to save player's vertical speed when dash hits the ground, or when the dash starts on ground. Then `DashUpdate` method is changed to return previously saved vertical speed to the player if they aren't on the ground and current vertical speed is zero (along with current `DashDir.Y`).

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/GultraCancel.cs)