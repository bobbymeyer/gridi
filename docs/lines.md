# lines

A line carries state, not just a connection.

| Property | Behaviour |
| --- | --- |
| Channels | A set, each with its own output, transpose and velocity. One pulse fans out across all of them. |
| Channel mode | Inherit passes on what arrived; Set here overrides from this line down. |
| Scale and key | Same two modes. Set here retunes everything the line feeds. |
| Travel | Read-only. The line's length in cells, and what that comes to in beats. |
| Extra delay | 0–4 beats on top of the travel time, for anything the grid cannot say. |
| Mute | Stops passing pulses without unpatching. |

Scales: Major, Nat Minor, Harm Minor, Mel Minor, Dorian, Phrygian, Lydian,
Mixolydian, Locrian, Maj Pent, Min Pent, Blues, Whole Tone, Chromatic.

Degree overflow: `Extend` carries past the end of the scale into the next
octave, `Fold` wraps inside one octave, `Clamp` stops at the top.
