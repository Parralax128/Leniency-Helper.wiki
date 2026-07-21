### General info
Allows grounded ultras to return their vertical speed in mid-air.

### Purpose
Being too low at the start of the ultra can make it accidentally transform to the grounded ultra. The tweaks allows to revert such gultras.

### Implementation
Firstly, the tweak modifies the `OnCollideV` and `DashCoroutine` methods in order to save player's speed when dash hits the ground, or when the dash starts on ground. Then `DashUpdate` method is changed to return previously saved speed and `DashDir` under several conditions:
- there is speed saved (saved speed is set to _null_ on dash begin)
- player is not on ground
- `Speed.Y` is _0_
- `DashDir.Y` is _0_ (diagonal dash is normally converted to horizontal when ultra-boost is gained)

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/GultraCancel.cs)