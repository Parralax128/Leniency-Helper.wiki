### General info
Converts forward supers/hypers into reversed ones on late directional input timings.

### Purpose
Reverse hypers/supers tend to require specific precise timing of the opposite directional input: early ones risk redirecting the dash, while late inputs result in normal (forward) hypers/supers. This window gets stricter with dash length reduction, which might be required due to tight gameplay packing or appear as a result of improper setups. The tweak makes directional input unreliant on the jump timing (while performing said tech), significantly increasing this timing window.

### Settings
<ins>Redirect timing</ins> - time during which player can reverse their tech

### Implementation
_wip_

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/LateReverses.cs)