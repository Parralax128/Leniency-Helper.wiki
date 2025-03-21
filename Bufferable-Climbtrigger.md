### General info
Forces block triggering on climbjumps and while flying up.

### Purpose
There are unfavorable cases related to block triggering:
- Upward momentum cancels block triggering
- Buffered climbjumps can be performed on 3px distance from the block which often cancels block triggering

Both of those are often unintended by mappers.

### Settings
**_Instant upward climb-activation_** - allows block triggering while flying up

### Implementation
Firstly, the tweak inserts `CollideFirst` method at the end of `WallJumpCheck` in order to get an exact `Solid` to walljump off at the current frame. Then this solid gets a `ForceRideComponent` under one of following conditions:
- if player is performing a climbjump
- 
The component can also be given if the only thing that doesn't allow player (in `Normal state`) to grab the solid  is their `Speed.Y` being less than 0 (in Celeste negative Y-values mean up direction).
`ForceRideComponent` itself doesn't do anything, it only serves to mark solids that could potentially be triggered. Unfortunately different blocks are using different ways to check if player is grabbing them, so the tweak changes several methods at a time, so if the solid has `ForceRideComponent`, the methods act as if player is grabbing the solid, removing the component from it.
Additionally, the tweak changes Solid `MoveHExact` and `MoveVExact` methods, so that solid doesn't move player with itself in case player is not riding normally.

_P.S. as said before, different solid use different methods to check if the player is grabbing them, so, unfortunately, the tweak isn't gonna work with custom-coded solids that don't use vanilla check methods._ 

[Tweak source code link](https://github.com/Parralax128/Leniency-Helper/blob/fae13e270f70bf6ad79b55bed05774b68c4f9bb2/Source/Tweaks/BufferableClimbtrigger.cs)  
[ForceRideComponent code link](https://github.com/Parralax128/Leniency-Helper/blob/fae13e270f70bf6ad79b55bed05774b68c4f9bb2/Source/Components/ForceRideComponent.cs)