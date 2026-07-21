### General Info
Allows to climbtrigger solids for a few frames player is no longer riding it (via grabbing / standing on top)

### Purpose
Restrictive delay required for a climbtrigger often creates pesky timings those are frustrating to miss where players have to both
- Be as fast as possible
- At the same time wait for a block to become triggerable (like a zip mover or a core block)

### Settings
<ins>Trigger Delay</ins> - the maximal time gap (delay) between the end of player riding the solid and the climbtrigger

### Implementation
The tweak attaches a new `DelayedClimbtriggerComponent` to every `Solid`. The component introduces a timer when player is riding the solid (grabbing or standing on top). After that the tweak uses existing hooks from `BufferableClimbtrigger` to return the `Player` found instead of _null_ as the timer lasts.


[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/DelayedClimbtrigger.cs)