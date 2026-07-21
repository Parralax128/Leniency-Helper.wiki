### General info
Makes solids able to grant blockboosts for <ins>Protection time</ins> after its movement ceases.

### Purpose
While vanilla game provides 9 additional frames of blockboosts when a gimmick stops moving, they apply only when player was riding the gimmick beforehand. This tweak allows to blockboost off solids, which just finished their moving cycle, covering this missing bit of leniency.

### Settings
<ins>Protection time</ins> - additional time after a stop, that solids save their blockboost for

### Implementation
The tweak adds a special `SolidLiftboostComponent` to each `Platform` entity on the level. When any `Platform` moves, its `SolidLiftboostComponent` saves the liftspeed for <ins>Protection time</ins>.  
During this time period, all currently riding `Actors` gain the saved `liftspeed` on `Platform.Update`, even if native platform's `LiftSpeed` reaches _0_.


[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/SolidBlockboostProtection.cs)