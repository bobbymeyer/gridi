# sounds

**Sounds**, on the library tab, lists the channels a patch plays on, worked out
from the graph, and sets a General MIDI program for each. Gridi sends them as
program changes 50ms before the first note, so a receiving module is on the
right sound before it has anything to play.

| | |
| --- | --- |
| Numbers | 0–127, as they go down the wire. Every printed GM chart counts from 1 |
| Channel 10 | Offered as kits rather than instruments |
| Leave as it is | No entry, no program change: the device keeps whatever it had |

Bank select is not sent, so a module with more than 128 sounds needs its bank
chosen on the device.

What the library asks for:

| Patch | ch 1 | ch 2 | ch 3 | ch 4 | ch 10 |
| --- | --- | --- | --- | --- | --- |
| Bossa Nova | | Acoustic Bass | Acoustic Guitar (nylon) | Flute | |
| Samba | | Acoustic Bass | | | Standard Kit |
| House | | Synth Bass 1 | Electric Piano 1 | | Electronic Kit |
| Hip-Hop | | Electric Bass (finger) | | Vibraphone | Standard Kit |
| Ambient | Pad 2 (warm) | | | | |

Ambient also sends CC 74 from an LFO, which is filter cutoff by convention.
