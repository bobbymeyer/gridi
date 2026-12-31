# soundfont

Gridi ships with **GeneralUser GS 2.0.3 by S. Christian Collins**, and fetches
it on the first press of play. 261 instruments and 13 drum kits in 32MB — too
much to spend on somebody who has not asked to hear anything yet, which is what
loading it on boot spent.

Deferring it moves the cost to the press, so the press has to account for it. A
panel in the corner of the grid names the font, draws a bar and counts the
megabytes as they land, which means reading the response as a stream rather
than waiting on `arrayBuffer()` for a number that only arrives once there is
nothing left to report. It never blocks: the transport starts on the beat it
was pressed, those first notes go to the built-in voices and to MIDI, and the
sound fills in underneath. A response that does not declare its length — a
chunked reply, or one the server compressed — gets a bar that paces rather than
one that invents a fraction.

<https://www.schristiancollins.com/generaluser>

His licence is in `soundfont/LICENSE.txt`, unaltered. It permits use in
software projects and redistribution, and asks that nobody link directly to his
download files — which is why the copy is in this repository rather than
fetched from his site. If you get use out of it,
[buy him a coffee](https://buymeacoffee.com/schristiancollins).

Drop any other `.sf2` on the canvas to play through that instead.

| | |
| --- | --- |
| Format | SoundFont 2, sixteen or twenty-four bit. Compressed `.sf3` is not read |
| Stereo | A zone naming one half of a pair plays both, placed left and right. A font that names both itself keeps its own panning |
| A dropped font | Kept in IndexedDB, so it survives a reload. **forget it**, in the Sounds panel, goes back to the bundled one |
| Channel 10 | Looked up in bank 128, where a General MIDI font keeps its kits |
| Modulators | Velocity and key number, over the two default routings. A font's own replace a default that reads and writes the same things |
| Not read | Modulators sourced from the wheel, the pedals, aftertouch or the bender, since none of them reach the internal player. Reverb and chorus sends, which Gridi has nowhere to put. Samples that live in a synthesiser's ROM, which a file holds the header of and none of the sound |

Velocity goes through the font rather than around it: it reaches loudness and
filter cutoff by the routings the font carries, so an instrument gets darker as
well as quieter as you play softer.

Samples are decoded when a preset is first played and kept after, so a
thirty-megabyte font costs the file plus the few sounds a patch uses.

With no font at all, Note nodes audition through a single triangle oscillator.
That is a click track for building a patch, not an instrument.
