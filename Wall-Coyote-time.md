### General info
Adds special coyote time given by walls, which allows to perform walljumps, climbjumps and wallbounces for <ins>Wall coyote time</ins> after leaving a wall.

### Purpose
Normal (floor) coyote time is a leniency mechanic, designed to prevent unfair falls when player expects a very late jump off the edge of a platform, which is usually associated with high horizontal movespeed of a character. Having a lot of intended (and unintended) potentially precise wall-related tech, Celeste often expects players to perform very late moves off walls as well, while not providing any similar leniency mechanics. The current tweak fills this gap, significantly extending walljump/climpjump/wallbounce timing windows in the context of high-speed vertical moves and short walls, while also increasing leniency for moves that imply delayed timings by themselves (notably late wallbounces, jumps off the despawning blocks and ceiling pops).

### Settings
<ins>Wall coyote time</ins> - additional time for wall-related tech, provided after leaving a wall.

### Implementation
The tweak adds a `WallCoyoteFramesComponent` to the player, setting a special `wallCoyoteTimer` along with a _wall type_ (being `Left`, `Right` or `Both`).  
The `WallJumpCheck` is hooked to return _true_ when `wallCoyoteTimer` is counting down.`useOrigWJCheck` flag is used to ensure that `WallCoyoteFramesComponent` uses the original `WallJumpCheck` method to prevent generating more coyote frames after leaving the wall.  
Then, tweak hooks various wall jump methods (`ClimbJump`, `WallJump` and `SuperWallJump`) to consume the `wallCoyoteTimer`, while also setting player's `Speed.X` to _0_ for `Both` _wall type_ to enable completely vertical walljumps and wallboucnes.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/WallCoyoteFrames.cs)