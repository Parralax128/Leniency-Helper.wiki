### General info
Celeste allows player to retain speed for a few frames after colliding with a wall, though vanilla requires player to face forward. The tweak removes this restriction.

### Purpose
Early redirections on hitting a corner cause a speed loss, which might be unintended in the context of input-dense techspam maps.

### Implementation
Vanilla cancels speed retention unless player speed is co-directed with their facing. The tweak replaces this check, performing retention if absolute value of `player.Speed.X` is less than 40 (as if player moved in the same direction for 0.06s after the wall collision).

Additionally, the tweak increases the horizontal distance of `CollideCheck` (wall collision detection) from 1 to 4 pixels.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/65e3bc97dec886bbe9b0677db86b15756196ddb3/Source/Tweaks/BackwardsRetention.cs)