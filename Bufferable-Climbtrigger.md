### General info
Allows to trigger blocks despite flying up and to directly trigger them on climb-jumps.

### Purpose
In vanilla blocks can be triggered by grabbing, which requires player entering climb state, which can be gained unless player is flying up. Buffering climb-jumps quite often causes blocks to not be triggered, which is usually unintended in maps that don't base on slow gameplay. The tweak allows to trigger blocks even if player is flying up or directly on climb-jumps.

### Settings
**Disable instant upward climb-activation**  
\      if enabled, the tweak will trigger blocks only on climb-jumps.

### Implementation
Firstly, the tweak changes `WallJumpCheck` method in order to get an exact `Solid` player can wall jump off now. Then this `Solid` gets a `ForceRideComponent` on climb-jumps. The component can also be given if the only thing that doesn't allow player (in `Normal state`) to grab the solid  is their `Speed.Y` being less than 0 (in Celeste negative Y-values mean up direction).
`ForceRideComponent` itself doesn't do anything, it only serves to mark solids that could potentially be triggered. Unfortunately different blocks are using different ways to check if player is grabbing them, so the tweak changes several methods at a time, so if the solid has `ForceRideComponent`, the methods act as if player is grabbing the solid, removing the component from it.  
Additionally, the tweak changes Solid `MoveHExact` and `MoveVExact` methods, so that solid doesn't move player with itself in case player is not riding normally.

_P.S. as said before, different solid use different methods to check if the player is grabbing them, so, unfortunately, the tweak isn't gonna work with custom-coded solids that don't use vanilla check methods._ 

[Tweak source code link](https://github.com/Parralax128/Leniency-Helper/blob/fae13e270f70bf6ad79b55bed05774b68c4f9bb2/Source/Tweaks/BufferableClimbtrigger.cs)  
[ForceRideComponent code link](https://github.com/Parralax128/Leniency-Helper/blob/fae13e270f70bf6ad79b55bed05774b68c4f9bb2/Source/Components/ForceRideComponent.cs)