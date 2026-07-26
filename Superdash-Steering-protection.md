### General info
In vanilla, superdashes can only steer if the difference between aim and current superdash angles doesn't exceed 90 degrees. The tweak removes this restriction.

### Purpose
_wip_

### Implementation
Vanilla Celeste prohibits superdash steering when the cosine of an angle between the current `Speed` and the target direction is under _0.1_. The tweak hooks the `DashUpdate` method to bypass this check.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/SuperdashSteeringProtection.cs)