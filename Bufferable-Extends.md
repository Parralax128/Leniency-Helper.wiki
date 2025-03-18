### General info
Makes jump timing for extended supers/hypers bufferable.

### Purpose
Sometimes even gm+ players can fail at extending tech, and the more dense gameplay, the easier it is to fail. So the tweak extended tech more convenient, especially for input-dense maps.

### Implementation
The tweak adds custom check before `SuperJump` in `DashUpdate`. If the check returns false, super/hyper isn't performed at the current frame, so the jump input is buffered (in case jump button is still held). The check itself returns false if several conditions are passed:
- player dashes amount is greater or equal to player `MaxDashes`
- ground refills are enabled
- player `dashRefillCooldownTimer` is less than jump buffertime
- player will be on ground when their `dashRefillCooldownTimer` less than or equal to 0
- jump is not performed in first 2 frames of dash
- if `dashRefillCooldownTimer` is less than or equal to 0, player can physically refill their dash (`RefillDash` method returns true)