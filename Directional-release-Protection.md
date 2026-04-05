### General info
Saves dash aim and jump direction for <ins>Protection time</ins> even if the directional inputs are released.  
Dashes/jumps consume these saved inputs. Optionally affects feathers and superdashes, ensuring sucessfull 8-directional snapping for <ins>Protection time</ins>.

Functionally is a directional input buffer mechanic.

### Purpose
A lot of directional-heavy tech (reverse wave/superdashes, optimized speedtech) relies on said inputs being held for multiple consecutive frames, which is often ignored by mappers. Resulting gameplay segments suffer from awkward release timings, which are required to avoid redirects and unwanted neutral inputs, and these become progressively tighter as density increases.

In the context of supedashes and feather, early directional input releases result in unexpected movement angles, which are usually impossible to react to because of visual unreadability due to rapid movement (very common in speedtech-heavy superdash gameplay) and/or tight active time limitations.

### Settings
- <ins>Protected jump direction</ins> - specified single directional input, that gets consumed by a next jump
- <ins>Protected dash direction</ins> - specified single directional input, that gets consumed by a next dash
- <ins>Protection time</ins> - time, which directional inputs are saved for (the buffer window)
- <ins>Affect Feathers</ins> - toggle feather-related functionality
- <ins>Affect Superdashes</ins> - toggle superdash-related functionality

### Implementation
Every frame the tweak checks for the directions pressed both for _Move_ and _Aim_ (_Move_ is for jumps and _Aim_ is for dashes, boosters, superdash & feather aim). The code introduces separated timers for the both X/Y axes for _Move_ and _Aim_ starting them when a direction defined in settings is held.
The saved directions are only used at player not inputting directions and the appropriate timer lasting.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/DirectionalReleaseProtection.cs)