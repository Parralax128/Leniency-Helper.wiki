### General info
Sets the max walkspeed as minimum on jumps and bounces, unless no horizontal directions are held.

### Purpose
Walking in general is associated with lengthy acceleration periods which results in highly variable jumping/bouncing trajectories those depend on starting player speed, the direction input timings and jump/bounce timing.  
The acceleration period exists mostly for aesthetical purposes, however creating a variable and hardly readable delay before the jump/bounce, especially at low friction (e.g. duck state, ice floors or cold core mode).  

The tweak ensures that a players instantly gains all the speed before jumping or bouncing.  

_P.S. "bouncing" here refers to the bounces off Puffers or Ice balls_

### Implementation
_wip_

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/InstantAcceleratedJumps.cs)