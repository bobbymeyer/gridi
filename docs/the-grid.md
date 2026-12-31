# the grid

A grid cell is worth a note value. A pulse crosses one cell in that much
musical time, so a line's length is how long its pulses take to walk it.
Moving a node retimes the patch.

| Setting | Effect |
| --- | --- |
| Grid | What one cell is worth: 1/1 to 1/32, plus 1/4T, 1/8T, 1/16T. Default 1/16. |

The field is ruled in three weights: light for the cell, medium for the beat,
heavy for the bar. They follow the grid setting.

Select a line to read its length in cells and what that comes to in beats.

| Node | What distance does to it |
| --- | --- |
| Split | Fans out on one instant; each branch lands by its own length. Level branches arrive together, a row apart flams. |
| Logic | Its feeds must be drawn the same length, or the pulses it catches never coincide. |
| Param, Node scope | Writes when the pulse passes it; the target reads when its own pulse arrives. Place it near its target, or use Signal scope, which rides with the pulse. |
| Key, latched | Writes the project key. Notes read it when they sound, so a chord change lands on the bar however far the pulses have to travel. |
