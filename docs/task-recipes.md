# task recipes

## drive a DAW

1. Open a virtual MIDI port: IAC Driver on macOS, loopMIDI on Windows.
2. Press **Enable MIDI**, pick slot **A**, choose that port.
3. Set the DAW to receive on it, and to external sync if it should follow the
   tempo.
4. Select the line feeding your Note nodes, set channels to **Set here**, pick
   the channels.

## drive two instruments from one pulse

1. Bind slot **A** and slot **B** to different devices.
2. Select the line, **Set here**, pick output **A** and its channels.
3. Switch the output selector to **B** and pick its channels.
4. Give the B channels a transpose if the second instrument sits in another
   register.

## send a filter sweep

1. Place an **LFO** and a **Param** node, and patch LFO into Param.
2. On the Param node, set Scope to **CC** and Controller to the number the
   instrument listens on — 74 is filter cutoff by convention.
3. Select the line between them, **Set here**, pick the output and channel.
4. On the LFO, set Cycle to the sweep length and From/To to the range.
5. Patch a Pulse into the LFO to restart the sweep in time.

## put two parts in step

1. Patch a **Split** into two Note nodes.
2. Put both Note nodes in the same row as each other. Equal lengths, so their
   pulses arrive together.
3. Drag one of them a row down and play it again: the line got longer, so that
   part is now late. Select the line to see by how much.
4. Use the **Grid** setting to scale the whole patch at once — 1/16 halves every
   travel time, 1/4 doubles it.

## share a patch

1. Give it a name on the library tab.
2. **Save**. The file lands in your downloads, named after the patch.
3. Send the file, or its text.
4. They drop it on their canvas, or paste it there.

## follow another sequencer

1. Choose the master's port under **MIDI in**.
2. Press **Sync**. The tempo readout follows the master and the project BPM is
   left alone.
3. Press play on the master.

## play the patch from a keyboard

1. Choose the keyboard's port under **MIDI in**.
2. Place a **MIDI In** node and patch it into a Note node.
3. Set Played note to **Key** to retune the patch from the pitch played,
   **Transpose** to shift it, **Gate** to ignore the pitch.
4. Start the transport; played notes need it running.
