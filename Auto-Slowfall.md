### General info
Auto Slowfall forces full-height for all jumps and bounces.

### Purpose
Accidental short-jumping is often an issue in some maps:
* moce-likes tend to force full-jumping, which is usually performed by permanently holding an additional Jump button
* input dense techspam sometimes gets unnecessary precise when a mapper accidentally forces a suboptimal move

### Implementation
The tweak sets the `AutoJump` to true at the start of player `NormalUpdate` (player's update in `Normal` state), which normally causes player to have less gravity during jumps and bounces out of `PufferFishes`/`IceBalls` etc.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/65e3bc97dec886bbe9b0677db86b15756196ddb3/Source/Tweaks/AutoSlowfall.cs)