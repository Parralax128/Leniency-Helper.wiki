### General info
Extends player dash attack timer on picking up a holdable.

### Purpose
Quite a lot of holdable tech related to other entities relies on dash cancelling through pickup, and utilizing the leftover dash attack to interact while holding. As the default dash attack timer is relatively short, these moves are very position- and timing-sensitive, which renders them rather inconsistent and locks them behind significant skill and knowledge check.  

This tweak makes dream smuggles (along with similar kevin, button, etc interactions) significantly more approachable.

### Settings
<ins>Extend time</ins> - how much extra frames of dash attack player receives on pickup

### Implementation
The tweak simply hooks the `Player.Pickup` method to add the <ins>Extend timing</ins> to the `dashAttackTimer` in under a couple of conditions:
- the timer has not expired yet
- the pickup was successfully performed 

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/ExtendDashAttackOnPickup.cs)