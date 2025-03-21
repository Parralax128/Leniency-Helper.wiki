### General info
Makes jump timing for extended tech (supers/hypers) bufferable.

### Purpose
Accidental unextended tech sometimes makes gameplay frustrating, especially in input-dense maps.

### Implementation
The tweak adds custom check before `SuperJump` in `DashUpdate`. If the check returns false, super/hyper isn't performed at the current frame, so the jump input is buffered (in case jump button is still held). The check itself returns _false_ if several conditions are passed:
- player dashes amount is less than player `MaxDashes`
- ground refills are enabled
- player `dashRefillCooldownTimer` is less than jump buffertime
- player will be on ground when their `dashRefillCooldownTimer` is less than or equal to 0
- jump is not performed in first 2 frames of dash  

The check returns _true_ if player cannot physically refill their dash (`RefillDash` method returns false) while `dashRefillCooldownTimer` is less than or equal to 0 (or if 1 or more conditions for _false_ result isn't passed)

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/fae13e270f70bf6ad79b55bed05774b68c4f9bb2/Source/Tweaks/BufferableExtends.cs)