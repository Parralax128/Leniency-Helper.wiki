### General info
Allows to perform backboosts even after releasing opposite direction for some time.

### Purpose
Backboosts are quite tight, which is mostly caused by required timed press and release of the opposite direction. The way these timings align forces a player to turn back as fast as possible while unfairly punishing them for the wrong throw direction. Directional timings become especially obscure in a context of earliest possible backboosts, relying on minimal hold time, which renders the timing to be functionally blind under a lack of visual response.

### Settings
- <ins>Early backboost timing</ins> - time period, during which opposite directional inputs are saved until the holdable throw becomes possible
- <ins>Late backboost timing</ins> - the same but related to backboosts after the moment holdable throw becomes possible
- <ins>Count time in frames</ins>

### Implementation
Every frame the tweak calculates `saveDuration` (the time for directional inputs are preserved for), as well as checking for player `moveX` (horizontal input). `saveDuration` becomes <ins>Early backboost timing</ins> during the pickups or while `minHoldTimer` lasts, otherwise becoming <ins>Late backboost timing</ins>. If right direction is pressed, the tweak introduces `rightTimer` for `saveDuration`, on the other hand introducing `leftTimer` for the same time. Afterwards the tweak overrides player `Facing` and `Input.MoveY` on Throws in order to perform a backboost. `Facing` is overriden if opposite direction's timer hasn't ended up; and `Input.MoveY` is replaced with _0_ in order to prevent neutral drops in case `Facing` replacement happened.  
After the Throw player `Facing` and `Input.MoveY` are reverted.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/BackboostProtection.cs)