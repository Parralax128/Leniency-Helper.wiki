### General info
Makes normal supers and hypers possible when player delays jump past the end of the dash.

### Purpose
Failed wave/hyper dashes are typically a consequence of late jump timings, which might happen due to both improper setups and player's mistakes. While being its own separate tech, they're usually unwanted in most scenarios. This tweak converts some of them back to successful tech.

### Settings
<ins>Protected tech time</ins> - additional jump timing after the end of the dash

### Implementation
The tweak introduces a special timer which starts on `DashEnd` for the <ins>Protected tech time</ins>. While it's active, the next `Jump` gets replaced with a `SuperJump`. If initiating dash was crouched or directed down-diagonally, tweak sets `Ducking` to _true_ before aforementioned `SuperJump`.  
Crouched dash detection checks for ducking on `DashEnd`, while down-diagonal dash detection checks for `DashDir.X != 0f && DashDir.Y > 0f` on `DashCoroutine`.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/NoFailedTech.cs)