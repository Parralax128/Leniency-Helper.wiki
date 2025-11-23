### General info
Makes jump timing for extended tech (supers/hypers) bufferable.

### Purpose
Accidental unextended tech sometimes makes gameplay frustrating, especially in input-dense maps.

### Settings
- <ins>Force wait for refill</ins> - if enabled, the tweak bypasses all additional checks, cancelling supers/hypers unless a dash is refilled.  
- <ins>Buffer timing</ins> - customizable buffer time for jump in extended tech
- <ins>Count time in frames</ins>

### Implementation
The tweak adds a custom check before `SuperJump` in `DashUpdate`. If this check returns _false_, super/hyper won't be performed at the current frame, thus jump could be buffered (unless the jump button is released). The check itself returns _true_ under one of the following conditions:
- dash count is at least equal to `MaxDashes`
- ground refills are disabled
- `dashRefillCooldownTimer` is at least equal to jump buffertime
- player won't be on ground the moment `dashRefillCooldownTimer` becomes negative or equal to 0 (there is no ground to refill a dash off)
- super/hyper is performed during first 2 frames of a dash
- player cannot physically refill their dash (`RefillDash` method returns false) while `dashRefillCooldownTimer` is negative or equal to 0 (or if at least one of conditions above isn't passed)  
_Handles cases where dash refill can't happen due to other helpers._

Enabling <ins>Force wait for refill</ins> setting leaves only the dash count check.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/BufferableExtends.cs)