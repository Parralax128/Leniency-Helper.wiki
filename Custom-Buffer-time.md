### General info
Makes jump, dash and demo buffer windows customizable.

### Purpose
Extending buffer window makes moves less punishing, especially for input dense maps.

### Settings
- <ins>Jump buffer time</ins>
- <ins>Dash buffer time</ins>
- <ins>Demodash buffer time</ins>

### Implementation
The tweak simply sets jump, dash and crouch dash `BufferTime` values to the corresponding settings, using `0.08` (vanilla time) when disabled.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/CustomBufferTime.cs)
