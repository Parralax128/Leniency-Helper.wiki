### General info
Prevents accidental walljumps in favor of buffered corner-corrected supers/demohypers.

### Purpose
While player usually expects their horizontal dash + jump into a solid's corner to convert into a super/demohyper, game prioritizes buffering walljumps over cornercorrecting onto the top of the solid, thus forcing player to time their jump. This tweak swaps said priorities around.

### Implementation
The tweak hooks into `DashUpdate` and `RedDashUpdate` methods. Before each `WallJump` call, it searches for each `WallJumpCheck`, and adds an additional check. It forces this specific `WallJumpCheck` to fail when a position with failed `WallJumpCheck` exists within the current corner correction range.

[Souce code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/SuperOverWalljump.cs)