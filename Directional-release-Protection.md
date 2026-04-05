### General info
Saves dash aim and jump direction for <ins>Protection time</ins> even if the directional inputs are released.  
Dashes/jumps consume these saved inputs. Optionally affects feathers and superdashes, ensuring sucessfull 8-directional snapping for <ins>Protection time</ins>.

### Purpose
A lot of directional-heavy tech (reverse wave/superdashes, optimized speedtech) relies on said inputs being held for multiple consecutive frames, which is often ignored by mappers. Resulting gameplay segments suffer from awkward release timings, which are required to avoid redirects and unwanted neutral inputs, and these become progressively tighter as density increases.

In the context of supedashes and feather, early directional input releases result in unexpected movement angles, which are usually impossible to react to because of visual unreadability due to rapid movement (very common in speedtech-heavy superdash gameplay) and/or tight active time limitations.

### Settings
- <ins>Protected jump direction</ins>
- <ins>Protected dash direction</ins>
- <ins>Protection time</ins> - time directions are saved for
- <ins>Affect Feathers</ins> - 
- <ins>Affect Superdashes</ins> - 

### Implementation
_wip_

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/DirectionalReleaseProtection.cs)