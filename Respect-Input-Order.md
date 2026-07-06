### General Info
The tweak introduces an input queue, restricting input presses unless buffer timer of every input before is expired or gets consumed (the game consumes input's buffer timer when it performs the move)

The "inputs" here means dash, jump, demo and grab.

### Purpose
Sometimes moves are performed not in the order player inputted them due to different reasons, for example, a dreamhyper converting into jump + dash because of the dash cooldown, or an ultra becoming unintended gultra. The tweak prevents such cases

### Settings
<ins>Affect Grab</ins> - whether tweak should take grab into account as well as restrict its presses.

### Implementation
As said before, the tweak introduces the input queue. It consists of lists of different inputs pressed at exact frame.
Then for each input `consumed` is set to last element of the queue **not** containing the input (`consumed` set to _true_ normally means the input cannot be pressed).
After update, every input of the last element is checked: in case its buffer timer is expired, the element gets removed from the queue.

[Source code link](https://github.com/Parralax128/Leniency-Helper/blob/main/Source/Tweaks/RespectInputOrder.cs)