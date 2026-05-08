### General info
Increases walljump/wallbounce range from Ice walls by <ins>Additional wall leniency</ins>.

### Purpose
Ice walls are often used to indicate wallbounceable/walljumpable surfaces, however their thick texture makes walls difficult to use as visual cues for said moves, which becomes exceptionally annoying when chained through the whole map or added on top of fast-paced gameplay.  

Taking a different approach from optional Better Ice Walls mod, this tweak forcefully extends _wallbounce_/_walljump_ range for surfaces with attached ice walls, thus compensating for unclear visual performance and turning these entities into optional leniency enchanters.

### Settings
<ins>Additional wall leniency</ins> - extra range, that player receives from surfaces with attached ice walls

### Implementation
The tweak deeply hooks into `Player.WallJumpCheck` to replace default _wall leniency_ range while still reliably checking against spikes and preserving the wall bouncing properties.  
At first, a special `GetNewLeniency` method is introduced. It accounts for vanilla and [Shroom Helper's](https://github.com/CommunalHelper/ShroomHelper/blob/dev/Code/Entities/AttachedIceWall.cs) ice walls and also for **Dynamic wall leniency** from [another tweak](https://github.com/Parralax128/Leniency-Helper/wiki/Dynamic-wall-leniency). It works as follows:  
1. it replaces the given default value with one from **Dynamic wall leniency** tweak when player `Speed` is opposite to the check direction or when player is performing a wallbounce (`player.DashAttacking` and `player.SuperWallJumpAngleCheck`)
2. then the tweak scans the _wall leniency range_ (accounting for <ins>Additional wall leniency</ins>) for a `WallBooster` or an `AttachedIceWall` facing towards the player. The <ins>Additional wall leniency</ins> is added to the existing leniency if such is found.  

The `WallJumpCheck` is performed in 2 passes. The first moves the player towards the nearest `Solid` in the direction of the check. While this sequence actually moves the player towards the wall, it neither cannot kill they or interact with any entities. The second one performs the original check for a shifted coordinate, reverting the shift afterwards.  

Initially, a special `orig` boolean switch is introduced. When set to _true_ the method bypasses all of tweak's hooks. This switch is set to _true_ after the first pass, so the second one executes the original logic. It is also set to _true_ when neither of wall-leniency-related tweaks are enabled.  

#### Pass 1:
The game uses special boolean `flag` to determine whether to use default _wall leniency_ (3px in vanilla) or the _wallbounce leniency_ (5px in vanilla). At first, it is set to _true_ when a wallbounce is possible. The tweak saves `flag` (as `trueFlag`) before it could be reset to _false_ on detecting spikes.  

Then the hook injects `GetNewLeniency` for both default _wall leniency_ and _wallbounce leniency_, saving default _wall leniency_ (or overriding it with default _wallbounce leniency_).  
After this, right before the actual check, the tweak jumps to get the _wallbounce range_ in case false spike check prevented from this earlier. Later the `MovePlayer` method is injected. It takes custom _wall leniency_, the original value and the check direction to shift the player so they are exactly at the edge of the original leniency range relative to the wall. This ensures the upcoming Pass 2 evaluates spikes at the correct physical location, preventing the player from wallbouncing off spiked walls.
The hook jumps back to the start of the method after setting `orig` to _true_.

#### Pass 2:
Due to the `orig` being _true_, none of aforementioned hooks are not getting involved into original logic. However the tweak injects another method before every `return` call to revert the player `Position` (as it was before the `MovePlayer` shift).

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/IceWallIncreaseWallLeniency.cs)