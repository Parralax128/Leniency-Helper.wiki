### General info
Increases walljump/wallbounce range from Ice walls by <ins>Additional wall leniency</ins>.

### Purpose
Ice walls are often used to indicate wallbounceable/jumpable surfaces, however their thick texture makes walls difficult to use as visual cues for said moves, which becomes exceptionally annoying when chained through the whole map or added on top of fast-paced gameplay. Taking a different approach from optional Better Ice Walls mod, this tweak forcefully extends wallbounce/walljump range for surfaces with attached ice walls, thus compensating for unclear visual performance and turning these entities into optional leniency enchanters.

### Settings
<ins>Additional wall leniency</ins>

### Implementation
The tweak deeply hooks into `Player.WallJumpCheck` to replace default wall leniency range while staying stable at checking against spikes and preserving the wall bouncing properties.  
At first, a special `GetNewLeniency` method is introduced accounting for the **Dynamic wall leniency** from [another twek](https://github.com/Parralax128/Leniency-Helper/wiki/Dynamic-wall-leniency) and both vanilla ice walls (`WallBoosters`) and [Shroom Helper's attached alternatives](https://github.com/CommunalHelper/ShroomHelper/blob/dev/Code/Entities/AttachedIceWall.cs). It follow certain set of rules when calculating new wall leniency:
- it replaces the given default value with one from **Dynamic wall leniency** tweak when player `Speed` is opposite to the check direction or when player is performing a wallbounce (`player.DashAttacking` and `player.SuperWallJumpAngleCheck`)
- then the tweak scans the wall leniency range (accounting for <ins>Additional wall leniency</ins>) for a `WallBooster` or an `AttachedIceWall` facing towards the player

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/IceWallIncreaseWallLeniency.cs)