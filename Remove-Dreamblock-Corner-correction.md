### General info
Removes corner correction onto dreamblocks.

### Purpose
Being a solid entity, dreamblock triggers corner correction mechanics whenever they apply, which are prioritized over entering it. This behaviour is unintended in most cases and results in failed dreamblock interactions, while mappers might not always be able to increase dimensions entities to prevent such occurrences. This tweak ensures that corner correction onto dreamblocks never happens.

### Implementation
The tweak hooks `OnCollideH` and `OnCollideV` methods responsible for corner correction, cancelling it along with the auto-ducking if the player is colliding with a dream block (offset by 1 pixel in collide checking direction).

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/RemoveDBlockCCorrection.cs)