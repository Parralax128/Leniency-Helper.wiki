### General info
Removes corner correction onto dreamblocks.

### Purpose
Being a solid entity, dreamblock triggers corner correction mechanics whenever they apply, which are prioritized over entering it. This behaviour is unintended in most cases and results in failed dreamblock interactions, while mappers might not always be able to increase dimensions entities to prevent such occurrences. This tweak ensures that corner correction onto dreamblocks never happens.

### Implementation
The tweak hooks `OnCollideH` and `OnCollideV` methods responsible for corner correction, cancelling them if the player collides with a dream block. This collision check is offset by 1 pixel towards player's current `move speed` to allow entering. The tweak also prevents auto-ducking into 1-tile gaps when it would get prioritized over entering a dreamblock.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/RemoveDBlockCCorrection.cs)