# library

**Library** is the second tab in the header, and it is the patch's tab as well
as the shelves': the patch's name and what can be done to it — new, demo, keep,
save, open, sounds — sit over two rows of patches. Picking one opens it like
any other patch, undo included, and the row stays where it is, so the shelf is
still there to try the next one from.

**ships with** is the five below, each with what it is. **Copy** on one puts it
on the row underneath under a name of its own — "Bossa Nova copy" — and leaves
the canvas alone, because copying is not opening.

**yours** is what this browser has been asked to keep. **Keep** puts the patch
on the grid there, under whatever it is called; keeping it again under the same
name replaces it, which is what saving twice means anywhere else. **Rename**
edits the name in the cell it is in, and takes the patch's own name with it;
renaming onto a name already on the shelf is refused rather than allowed to
overwrite it. **Remove** takes one off, and asks first, because that is the one
thing here that undo cannot reach. They live in this browser's local storage and nowhere else — no account,
no sync, gone with the site data. **Save** is still how a patch leaves the
machine.

Gridi opens on Bossa Nova out of that library, so a first visit arrives at a
patch doing the thing the app is for rather than at an empty grid. **Demo** is
the other starting point: a patch of built-in voices, which needs no SoundFont
to make a sound.

| Patch | BPM | What it is |
| --- | --- | --- |
| Bossa Nova | 132 | Comp, bass, melody and a latched key on ii-V-I. The clave is five lines of different lengths out of one Split. |
| Samba | 100 | A bateria — surdo, caixa, ganzá, tamborim, agogô, cuíca — with a cavaquinho chopping off the beat, a bass that pushes into the surdo, and a flute over the top. Four bars of i-iv-i-v, all minor sevenths, so one shape in the cavaquinho's hand is right in every bar. The tamborim and the agogô come out of a portal: their figures cost more to draw than to play. |
| House | 124 | Four to the floor, offbeat bass and a stab. The open hat shares the kick's clock and is drawn an eighth longer. |
| Hip-Hop | 88 | Boom-bap kit with swung hats. One clock a bar, three kicks at their own distances. |
| Ambient | 60 | Five loops of 5, 7, 11, 13 and 16 beats, after the tape loops on *Music for Airports*. They come back into line once every 22 hours. |

The figures the percussion patches use, in sixteenths from the downbeat:

| Figure | Hits |
| --- | --- |
| Bossa clave, 3-2 | 0, 6, 12, 20, 28, over two bars |
| Samba surdo | 0 muffled, 4 open, in every 2/4 bar — the stroke everything else leans on |
| Samba caixa | sixteenths throughout, accented 0, 3, 6 of every eight: three, three, two |
| Samba tamborim | 0, 2, 3, 5, 9, 11, 12, 14, over two 2/4 bars, drawn out of a portal |
| Samba cavaquinho | 3 and 6 of every 2/4 bar |
| Hip-hop kick | 0, 7, 10 |

Drum voices are pinned with a chromatic line rooted at C, so a Note node's
degree is a General MIDI note number and the key never moves them.

Which drum matters as much as which hit. General MIDI's standard kit has a mute
surdo and an open one at 86 and 87, a cuíca at 78 and 79, a cabasa at 69 and a
pair of timbales at 65 and 66 — a samba played on a low tom and a tambourine
instead is a drum kit doing an impression of a bateria, which is what this one
used to be. The cavaquinho is General MIDI's banjo, its nearest neighbour.

## what keeps them moving

Every one of these patches hangs a few LFOs off the side of itself, wired to
nothing that sounds. Each drifts one number on one node — a clock's velocity, a
Chance node's odds, the rotation of a Euclid figure — and because they are
wired to nothing, they cannot move anybody's timing.

Velocity is the one worth understanding. A SoundFont routes it to filter cutoff
as well as to loudness, so a part played at one velocity is not merely
undynamic: it is one timbre, from the first bar to the last. That is what made
these sound like a demonstration rather than like playing. A CC sweep is no
help — a controller goes out of the MIDI port and straight past the player
built into Gridi, which reads a font's velocity and key routings and nothing
else.

The shape is **drift**, which eases between hashed values instead of coming
round: the twentieth bar is not the fourth, and the same seed gives the same
twentieth bar every time. Rates that share no factors — one bar against two
against four — mean the parts are never in the same place twice. Rendered for a
minute and a half, every channel of every patch now plays at between twenty
and seventy velocities, and no bar is an exact repeat of an earlier one; both
are checked in `tests/library.test.js`.

Patches live in `patches/`, listed in `patches/index.json`. Add one by saving a
patch into that folder and adding a line to the index. The ones that ship were
built by the scripts in `tools/`, because an offset is a distance and solving
several of them is arithmetic:

```sh
node tools/build.mjs
```
