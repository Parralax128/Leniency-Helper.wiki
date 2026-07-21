### General info
Forces block triggering on climbjumps and while flying up or dashing.

### Purpose
There are some unfavorable cases related to block triggering:
- Upward momentum cancels block triggering
- Block triggering doesn't happen during the dash
- Buffered climbjumps can be performed on 3px distance from the block, which often cancels block triggering

All of these are usually unintended by mappers.

### Settings
- <ins>Climbtrigger on Dash</ins> - allows to trigger blocks while dashing
- <ins>Instant upward Climbtrigger</ins> - allows to trigger blocks while flying up

### Implementation
The tweak uses its own variable called `safeClimbtriggerDir` to define player's `climbTriggerDir` (which represents left as -1, right as 1 and none as 0). This variable sets its value to:
- vanilla `climbTriggerDir` on `ClimbTrigger` method call
- player's `Facing` on climbjumps, on `NormalUpdate` while <ins>Instant upward Climbtrigger</ins> is enabled, and on `DashUpdate` while <ins>Climbtrigger on Dash</ins> is enabled.

Additionally, the tweak redefines responses of several methods related to solid grabbing:
- `Player.IsRiding` returns true if `useOrigCheck` is false and `safeClimbtriggerDir` is directed into the solid
- `GetPlayerClimbing`, vanilla and VivHelper CoreBlock's `WindUpPlayerCheck` return a nearest `Player` to the solid if `safeClimbtriggerDir` is directed into the solid
`useOrigCheck` is set to _true_ during `MoveHExact` and `MoveVExact` methods in order to prevent blockboosting and riding overall when a player is not actually grabbing the block.

_Different solid use different methods to check if the player is grabbing them, so, unfortunately, the tweak isn't gonna work with custom-coded solids that don't use vanilla check methods._

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/<img width="653" height="882" alt="image" src="https://github.com/user-attachments/assets/01a1985b-b578-4dfe-947a-47e71b552a3e" />/Source/Tweaks/BufferableClimbtrigger.cs)