# MIDI

Every control below is on the **MIDI in & out** tab, the second of the two in
the header.

| Control | Does |
| --- | --- |
| Enable MIDI | Requests access. Needs a user gesture and a secure context. |
| A B C D | Picks which output slot the device list and Clk apply to |
| Device list | Binds a device to that slot |
| Clk A–D | Whether that output receives clock |
| Clock | Whether clock is sent at all |
| Panic | All notes off on every output |
| MIDI in device | The port clock and played notes arrive on |
| Sync | Follow the incoming clock instead of the project tempo |

Outputs are named slots. A patch stores the slot letter; each machine binds its
own devices, remembered between sessions.

Sent: note on, note off, control change, program change, clock at 24 PPQN,
start, stop, continue, song position.

Received: clock, start, stop, continue, song position, note on.

On a single channel, note length is capped by the retrigger rate — two instances
of one pitch on one channel cannot overlap. Use different pitches or channels.
