### General info
Gradually shifts player towards trigger's node as player approaches it vertically.

### Purpose
Current trigger is designed to aid with horizontal-dependent setups in general (i.e. high-speed vertical dashes and sudden air-movement), while providing enough flexibility with approach speed and precision, thus being able to replace horizontal leniency related tweaks if required.  
Moreover, pixel perfect gaps sometimes happen to be a purely visual choice, contributing nothing to the routing, while still being inconsistent due to variable horizontal position.  
As a side-effect, it could be used to simulate fall cutscenes (as in the Mirror Temple A-side).

### Settings
- <ins>Direction</ins> - required vertical velocity sign
- [Easing](https://media.discordapp.net/attachments/1258783814226804766/1263882624623968366/image.png?ex=685a1dab&is=6858cc2b&hm=e8b645e27955346276783cb3319b74b77075c346caa402ccefd294614124ef52&=&format=webp&quality=lossless&width=1661&height=1279) - horizontal smoothing mode

### Usage guide
- Place a trigger before the moment you'd want to have player horizontal position setupped
- Choose appropriate vertical <ins>Direction</ins>
- Adjust the trigger's node according following guidelines:  
1. Player gets attracted the the node's horizontal position
2. Attraction ends when player reaches the node's vertical position. Leaving the node outside of the trigger decreases precision
3. Place the node further from player's entry position to decrease the approach velocity
- Try different <ins>Easings</ins> to modify the attraction trajectory

### Implementation
_wip_

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Triggers/SmoothHorizontalAlignmentTrigger.cs)