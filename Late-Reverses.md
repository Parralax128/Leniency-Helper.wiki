### General info
Converts forward supers/hypers into reversed ones on late directional input timings.

### Purpose
Reverse hypers/supers tend to require specific precise timing of the opposite directional input: early ones risk redirecting the dash, while late inputs result in normal (forward) hypers/supers. This window gets stricter with dash length reduction, which might be required due to tight gameplay packing or appear as a result of improper setups.  
The tweak makes directional input unreliant on the jump timing (while performing said tech), significantly increasing this timing window.

### Settings
<ins>Redirect timing</ins> - additional (past the jump) time, during which player is still allowed to reverse

### Implementation
The tweaks hooks into `Player.SuperJump` method to calculate the speed the player would have for a reverse and also start a `RedirectTimer` for the duration of <ins>Redirect timing</ins> if player's `Facing` matches the `Speed` direction.  

Then, on each update, the tweak applies the previously calculated speed in a case of `Facing` change within `RedirectTimer`.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/LateReverses.cs)