### General info
Forces player to be crouched on demodash.

### Purpose
Normally, a demodash is impossible to perform when player is already crouched due to demo/courched dash before or other reasons. This tweak helps to remove this restriction when it doesn't have any gameplay value but hurts the consistency.

### Implementation
In vanilla there is mandatory `!Ducked` check located in the `DashBegin` method before making the player's dash crouched. The tweak hooks the method to forcibly set `Ducking` to _true_ if demodash is performed.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/ForceCrouchDemodash.cs)