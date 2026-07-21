### General info
Makes dash refillable for a little time after leaving the ground.

### Purpose
While hyper/superdashes are possible to perform out of coyote frames, dash might fail to refill due to the player leaving ground before its cooldown expires. Thus, while execution of said extended supers/hypers is correct timing-wise, it results in a frustrating fails due to variable horizontal position.

### Settings
<ins>Refill coyote time</ins> - the time dash becomes refillable after leaving the ground

### Implementation
A special `RefillCoyoteComponent` Player component is introduced, hosting the `RefillCoyoteTimer`. The tweak hooks `orig_Update` method to check whether if the dash is refillable at current position, bypassing the `dashRefillCooldownTimer` check. In a case of successful check, the `RefillCoyoteTimer` is run for <ins>Refill coyote time</ins>.  
Then the component refills player's dash as `dashRefillCooldownTimer` expires during the `RefillCoyoteTimer`, aborting its timer after a refill.  
The `RefillCoyoteTimer` is also aborted on various player jump methods being `ClimbJump`, `Jump`, `SuperJump`, `WallJump` and `SuperWallJump`.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/RefillDashInCoyote.cs)