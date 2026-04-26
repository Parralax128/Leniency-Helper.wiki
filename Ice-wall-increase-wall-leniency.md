### General info
Increases walljump/wallbounce range from Ice walls by <ins>Additional wall leniency</ins>.

### Purpose
Ice walls are often used to indicate wallbounceable/jumpable surfaces, however their thick texture makes walls difficult to use as visual cues for said moves, which becomes exceptionally annoying when chained through the whole map or added on top of fast-paced gameplay. Taking a different approach from optional Better Ice Walls mod, this tweak forcefully extends wallbounce/walljump range for surfaces with attached ice walls, thus compensating for unclear visual performance and turning these entities into optional leniency enchanters.

### Settings
<ins>Additional wall leniency</ins> - extra range, that player receives from surfaces with attached ice walls

### Implementation
The tweak deeply hooks into `Player.WallJumpCheck` to replace default wall leniency range while still reliably checking against spikes and preserving the wall bouncing properties.  
At first, a special `GetNewLeniency` method which accounts for vanilla and [Shroom Helper's](https://github.com/CommunalHelper/ShroomHelper/blob/dev/Code/Entities/AttachedIceWall.cs) ice walls and also for **Dynamic wall leniency** from [another tweak](https://github.com/Parralax128/Leniency-Helper/wiki/Dynamic-wall-leniency). It works as follows:  
1. it replaces the given default value with one from **Dynamic wall leniency** tweak when player `Speed` is opposite to the check direction or when player is performing a wallbounce (`player.DashAttacking` and `player.SuperWallJumpAngleCheck`)
2. then the tweak scans the wall leniency range (accounting for <ins>Additional wall leniency</ins>) for a `WallBooster` or an `AttachedIceWall` facing towards the player. The <ins>Additional wall leniency</ins> is added to the existing leniency if such is found.  

The `WallJumpCheck` is performed in 2 passes. The first moves player towards the nearest `Solid` in the direction of the check. The second one performs untouched existing check for shifted coordinate returning the player back at the end.  

Initially, a special `orig` boolean switch is introduced. When set to _true_ the method bypasses all of tweak's hooks. This switch is set to _true_ after the first pass, so the second one executes the untouched logic. It is also set to _true_ when neither of wall-leniency-related tweaks are enabled.  

#### Pass 1:
The hook injects `GetNewLeniency` for both default wall leniency and wall bounce leniency saving the original value 

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/IceWallIncreaseWallLeniency.cs)