### General info
Makes Wall Boosters (wall conveyors) grant consistent speed and blockboost. Optionally makes max-height jumps bufferable.

### Purpose
Wall boosters are extraordinarily inconsistent due to:
- blockboost depending on the speed, which in turn is greatly affected by slow acceleration
- resulting max-jump height depending on initial vertical position  
(max-jumps are jumps off wallbooster's edge)

These factors often cause insufficient or excessive jump height, which is often unintended by mappers.

### Settings
- <ins>Custom acceleration</ins> - customizes player speed acceleration
- <ins>Instant acceleration</ins> - makes player speed accelerate instantly, ignores <ins>Custom acceleration</ins> if enabled
- <ins>Consistent blockboost</ins> - whether any blockboost received from the Wall Booster should be max non-reliant on current player speed
- <ins>Bufferable max-jumps</ins> - makes max-height jumps off Wall Boosters' top corners bufferable

### Implementation
_wip_

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/ConsistentWallboosters.cs)