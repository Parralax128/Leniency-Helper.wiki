### General info
In vanilla, player can be snapped down to the ground during the dash within a distance of 3 pixels. The tweaks makes this distance customizable, optionally making the distance depend on player speed.

### Purpose
Custom static snap down distance gives the precise control over the dash tech setups.
Dynamic snap down distance allows to fix the horizontal dash timings at high vertical speeds.

### Settings
- <ins>Static distance</ins> - distance player can be snapped down to the ground from
- <ins>Distance mode</ins> - decides whether snap down distance should depend on player speed and <ins>Snap down timing</ins> or just use the <ins>Static distance</ins>
- <ins>Snap down timing</ins> - time that player must spend to cover the snap down distance with their vertical speed

### Implementation
The tweak simply replaces the existing vanilla snap down distance with one from the settings. The distance is calculated based on the player's `Speed` if _**Dynamic**_ <ins>Distance mode</ins> is set.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/CustomSnapDownDistance.cs)