### General info
Makes unbuffered cornerboosts possible by preserving player's speed for <ins>Retain time</ins>.

### Purpose
Vanilla cornerboosts require buffered climbjumps, making these inputs unnecessarily dense compared to other pieces of dash-jump tech (i.e wallbounces, wavedashes), which gets progressively more noticeable in case of chained and reverse cornerboosts, to the point where players tend to use multiple jump inputs to match this density. This tweak provides additional jump frames after grabbing a wall, significantly lowering said density.

### Settings
<ins>Retain time</ins> - time cornerboost momentum is saved for

### Implementation
The tweak hooks `OnCollideH` player method to check whether they lost their horizontal speed, and if so, saving the previous speed and introducing the `retainCbSpeedTimer` for the <ins>Retain time</ins>.  
Then `ClimbJump` method is hooked to return the saved speed before the jump if timer hasn't expired and wasn't aborted.  
The timer is aborted if player gains a horizontal speed with opposite direction from saved value.  

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/RetainSpeedCornerboost.cs)

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/RetainSpeedCornerboost.cs)