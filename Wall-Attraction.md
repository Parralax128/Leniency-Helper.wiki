### General info
Places player onto the wall if they are trying to grab it within distance coverable in <ins>Approach time</ins>.

### Purpose
This tweak provides dynamic leniency for most moves, that require grabbing walls. It mostly affects gameplay, that implies variable trajectories (by design, such as air-movement-dependent or speedtech gameplay, or as the result of imperfect setups), which often results in being unable to reach walls, and thus frustratingly failing gimmick activations, climbjumps, lineups and other interactions. 

### Settings
<ins>Approach time</ins> - virtual time, that player is going to spend in order to reach the wall giving their current move speedddddd

### Implementation
The tweak simply places the player near the wall when the following conditions are satisfied:
- Player not is faced opposite from the `Speed` direction
- Player does not hold any `Holdable`
- Player is not moving upwards (`Speed.Y >= 0`)
- Player is not ducking or can unduck
- There is a `Solid` or `SidewaysJumpthru` within a range of <ins>ApproachTime</ins> multiplied by the speed
- There is no `ClimbBlocker` (like ice walls)

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/WallAttraction.cs)