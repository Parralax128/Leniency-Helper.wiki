### General info
Makes unbuffered cornerboosts possible by preserving player's speed for <ins>Retain time</ins>.

### Purpose
Vanilla cornerboosts require buffered climbjumps, making these inputs unnecessarily dense compared to other pieces of dash-jump tech (i.e wallbounces, wavedashes), which gets progressively more noticeable in case of chained and reverse cornerboosts, to the point where players tend to use multiple jump inputs to match this density. This tweak provides additional jump frames after grabbing a wall, significantly lowering said density.

### Settings
<ins>Retain time</ins> - time cornerboost momentum is saved for

### Implementation
The tweak hooks `OnCollideH` player method to check whether they lost their horizontal speed. If positive, it saves the previous speed and introduces a `retainCbSpeedTimer` for the <ins>Retain time</ins>.  
If this timer hasn't expired and wasn't aborted, tweak hooks`ClimbJump` method to return the saved speed. 
Timer gets aborted if the current `Speed` has opposite direction, compared to the saved value.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/RetainSpeedCornerboost.cs)