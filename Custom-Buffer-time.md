### General info
Makes jump, dash and demo buffer windows customizable.

### Purpose
Extending buffer window makes moves less punishing, especially for input dense maps.

### Settings
- <ins>Jump buffer time</ins>
- <ins>Dash buffer time</ins>
- <ins>Demo buffer time</ins>
- <ins>Count time in frames</ins>

### Implementation
When appropriate trigger or controller applies custom buffers, they are added in `new buffers` dictionary. Inputs' buffer windows is set to `new buffers` at the next frame, clearing `new buffers`. Buffer windows are reset on respawn (if the tweak isn't enabled, buffers are set to vanilla values (0.08s). If buffer windows are changed, but `new buffers` are empty the default values are set to current (instead of vanilla).

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/CustomBufferTime.cs)
