### General info
Sets the max walkspeed as minimum on jumps and bounces, unless no horizontal directions are held.

### Purpose
Walking in general is associated with lengthy acceleration periods which results in highly variable jumping/bouncing trajectories (which depend on starting player speed, the direction input timings and jump/bounce timing).
The acceleration period exists mostly for aesthetical purposes, while creating a variable and hardly readable delay before the jump/bounce, especially at low friction (e.g. duck state, ice floors or cold core mode).  
By hard-determining the lowest possible jump speed, this tweak ensures that player travels over the same trajectory with every jump.

_P.S. "bouncing" here refers to the bounces off Puffers or Ice balls_

### Implementation
The `Jump` and `Bounce` player's methods are hooked to call a custom method before them. The method sets player's `Speed` to `moveX * 90`, unless `moveX` is zero or absolute speed exceeds _90_.  

`moveX` is the move input direction (_-1_ for left, _1_ for right, or _0_ for neither). Don't be confused with facing!

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/InstantAcceleratedJumps.cs)