### General info
In vanilla, forcemove is given to the player through spring bounces, walljumps and bird flings. While in forcemove, the player is unable to choose direction for jumps, air movement and holdable throws. The tweak removes this restriction for super, hypers and throws.

### Purpose
Forcemove issues is something that prevents mappers from making active gameplay with gimmicks like spring or bird. The tweak allows to create facing-reliant moves in a context of fast-paced gameplay with aforementioned gimmicks.  
P.S. the tweak affects any forcemove, not just one gained from 2 entities

### Implementation
The tweak introduces the `UnforceFacing` function that replaces the given facing with one `Input.MoveX` is pointing currently. The function is used in IL hooks for several `Player` methods: climbjumps during `Normal` and `Dash` states, `SuperJump` and `Throw` methods.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/DisableForcemovedTech.cs)