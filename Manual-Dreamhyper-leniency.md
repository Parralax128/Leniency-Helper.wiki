### General info
_Manual_ dreamhypers are dreamhypers performed out of down-diagonal dashes. In vanilla, _manual_ dreamhypers become impossible as soon as the first frame of the dash ends. The tweak removes this restriction, sharing their jump timing with demo-dreamhypers.

### Purpose
Demo-dreamhypers are preferred over _manual_ ones in all cases that offer player a choice between them, which unintentionally introduces a new keybind (the crouch dash button) into some expert-difficulty maps, that wouldn't use it otherwise. At the same time, taking this choice away (i.e. by forcing _manual_ dreamhypers through required holdable tech) is an unreasonably toxic choice against players, that already got used to increased leniency of demo-dreamhypers.  
This tweak ensures that _manual_ and demo-dreamhypers share their jump timing windows, solving both of these issues.

### Implementation
The tweak hooks into `DashUpdate` method bypassing the `DashDir.Y < 0.1f` check for down-diagonal dashes that normally restricts the _manual_ dreamhypers after the frame of the dash. Down-diagonal dashes are checked with `DashDir.Y > 0f && DashDir.X != 0f`

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/ManualDreamhyperLeniency.cs)