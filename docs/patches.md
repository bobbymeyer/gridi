# patches

A patch is one JSON file: nodes, lines, tempo, grid, key. Name it on the
library tab; **Save** names the file after it, and **Keep** puts it on the
shelf there under the same name.

| To open one | How |
| --- | --- |
| A file | Drop it anywhere on the canvas, or press **Open** |
| A SoundFont | Drop the `.sf2` on the canvas too, replacing the bundled one |
| Its text | Paste it onto the canvas |

Opening replaces the canvas and goes on the undo stack. ⌘Z puts back what was
there.

Files are stamped `"app": "gridi"`. Anything that is not a patch is declined,
not opened. Files saved before the stamp are recognised by their shape and
still open.

Device bindings are not in the file. A patch names output slots A–D; each
machine binds its own devices.
