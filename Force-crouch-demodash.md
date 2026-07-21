### General info
Forces player to be crouched on demodash.

### Purpose
Normally, demodashes are impossible to perform while in crouch (due to a preceding demo/crouched dash or other reasons). In most cases this behaviour doesn't hold any gameplay value while reducing consistency, and this tweak allows to bypass it.
### Implementation
In vanilla there is a mandatory `!Ducked` check located in the `DashBegin` method before making the player's dash crouched. The tweak hooks the method to forcibly set `Ducking` to _true_ if a demodash is performed.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/ForceCrouchDemodash.cs)