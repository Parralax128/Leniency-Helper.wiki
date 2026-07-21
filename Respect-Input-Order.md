### General Info
The tweak introduces an input queue, restricting input presses until every preceding buffer timer expires or gets consumed. Thus game consumes buffer timers when said moves happen.

The "inputs" in question dash, demo-dash, jump, and grab.

### Purpose
Various gameplay scenarios result in moves performing with ordering, that doesn't match the input sequence. Such cases include dash cooldown interactions (i.e. dreamhyper converting into jump + dash due to dash cooldown expiring after the jump), or input priorities (i.e. ultra converting into gultra on instant jump + dash inputs due to dashes being prioritized over jumps). The tweak prevents such cases.

### Settings
<ins>Affect Grab</ins> - whether tweak should take grab into account, restricting this input as well. Since the tweak affects only bufferable inputs, this setting is usable only for custom-codded gimmicks that repurpose grab into a bufferable action.

### Implementation
As said before, the tweak introduces the input queue. Each item of this queue is a list inputs, that happened on a certain frame. Said items exist until their buffer timer expires (thus for 0.08s by default) or game consumes them.
The game wont's consume an input unless it's present in the oldest item of the queue. This restriction is implemented via raising respectful input's `consumed` flag.
After update, The tweak checks buffer timers of all inputs in the oldest item. If one of them expires, the whole item gets removed from the queue.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/stable/Source/Tweaks/RespectInputOrder.cs)