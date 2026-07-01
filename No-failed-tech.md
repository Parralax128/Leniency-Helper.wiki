### General info
Makes normal supers and hypers possible when player delays jump past the end of the dash.

### Purpose
Failed wave/hyper dashes are typically a consequence of late jump timings, which might happen due to both improper setups and player's mistakes. While being its own separate tech, they're usually unwanted in most scenarios. This tweak converts some of them back to successful tech.

### Settings
<ins>Protected tech time</ins> - additional jump timing after the end of the dash

### Implementation
The tweak introduces a special timer started on `DashEnd` for the <ins>Protected tech time</ins>. During this timer the first `Jump` is replaced with a `SuperJump` with `Ducking` set to _true_ for crouched and down-diagonal dashes.  
Crouched dashes are detected as player being ducked on the `DashEnd` while down-diagonal dashes are checked with `DashDir.X != 0f && DashDir.Y > 0f` on `DashCoroutine`.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/NoFailedTech.cs)