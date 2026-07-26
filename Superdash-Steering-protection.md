### General info
Vanilla superdashes are able to steer only if the difference between aim and current superdash angle stays below 90 degrees. The tweak removes this restriction.

### Purpose
High-difficulty speedtech-based superdash gameplay often expects player to steer dashes further than 90 degrees, which implies that player has to switch a directional input along one of axes during them. However, vanilla doesn't register opposite directional input alone as a turnaround, thus forcing additional inputs, which turn out to be unreasonably difficult to time due to high movespeed and visual noise during the dash, and also could be mistimed due to physical constrains (i.e. switching between up/down inputs via a single finger).  

This tweak significantly reduces input density, associated with superdash turnarounds, while removing these additional timings.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/SuperdashSteeringProtection.cs)
### Implementation
Vanilla Celeste prohibits superdash steering when cosine of the angle between the current `Speed` and the target direction less than _-0.1_.  
The tweak hooks the `DashUpdate` method to bypass this check.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/SuperdashSteeringProtection.cs)