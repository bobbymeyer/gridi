# nodes

| Node | In | Out | Does |
| --- | --- | --- | --- |
| Pulse | — | many | Emits on a beat at project BPM. Owns the feel and the starting key. |
| MIDI In | — | many | A note played on an attached keyboard sends a pulse from here. |
| Split | 1 | many | Sends one pulse down every outgoing line at once. |
| Logic | many | many | Fires when incoming pulses line up inside a window. |
| Chance | 1 | many | Lets a pulse through a set percentage of the time. |
| Router | 1 | many | Sends each pulse down a single outgoing line. |
| Portal | 1 | many | A hole in the grid: what arrives leaves from the other portals on its letter, on the same beat. |
| Note | 1 | many | Fires a scale degree as MIDI on every channel the line carries. |
| Voice | 1 | many | Two oscillators, a resonant filter and an ADSR, in the browser. |
| LFO | 1 | many | Sends a moving value down its lines many times a beat. |
| Param | 1 | many | Changes a value instead of firing a note, then passes the pulse on. |
| Key | 1 | many | Rewrites scale and key for everything downstream. |

## Pulse

| Control | Range |
| --- | --- |
| Active | on / off |
| Division | 1/1, 1/2, 1/4, 1/8, 1/16, 1/32, 1/2T, 1/4T, 1/8T, 1/16T, 1/4., 1/8. |
| Swing | 0–60%, delays every second step |
| poly steps / in the time of | 1–16 each, steps against divisions |
| Humanize | 0–40 ms |
| Euclid | hits, steps, rotate |
| Key from | project / this node |
| Base ch | 1–16 |
| Velocity | 1–127 |

## MIDI In

| Control | Range |
| --- | --- |
| Listen on | 0–16, zero is omni |
| Played note | Key, Transpose, Gate |
| Centre | 0–127, the note that means no transposition |
| Use velocity | on / off |
| Base ch | 1–16 |

## Split, Logic, Chance, Router

| Node | Control | Range |
| --- | --- | --- |
| Split | Stagger | 0–0.5 beat between branches |
| Logic | Mode | AND, OR, N, XOR |
| Logic | Needs | 1–8, in N mode |
| Logic | Window | 1–120 ms |
| Chance | Pass | 0–100% |
| Chance | Mode | Free, Drift |
| Router | Mode | Cycle, Ping, Rand, No rpt |

## Portal

| Control | Range |
| --- | --- |
| Letter | Any word. Portals sharing one are the same hole; case and spaces are ignored. |

Distance is time here, which is the whole idea and occasionally the whole
problem: a part that belongs on the other side of the grid has to be drawn on
the other side of the grid, and the drawing costs beats nobody asked for. A
portal is the exception, and the only one.

What arrives at a portal leaves from every other portal on its letter, at the
same instant, and carries on down their lines at the usual price. Nothing comes
back out of the portal it went into — a pulse that leaves where it arrived is
what a line is for — so two ends of one letter are a two-way hole, and three are
one way in and two ways out. A portal with nobody else on its letter swallows
what it is given, and says so.

Waves go through as well, so an LFO can reach a Param on the far side of a patch
without a line long enough to be a rhythm in its own right.

The library uses one where the drawing was the expensive part. A figure fanned
off a split pays for its own shape: every branch drops a row, a branch that
drops rows has to spend cells on the drop before it can spend any on being
late, and the whole figure waits until the steepest one fits. The samba
tamborim's eight hits span fourteen sixteenths and cost eighteen more than that
just to be drawn, so the part came in a bar and a half after it meant to. Out
of a hole — one entrance beside the clock, one exit a row, each exit drawn its
own offset — the only distance anybody pays is the offset itself, and the split
happens in the hole, which is what a figure is. The rhythm is identical; the
part speaks a bar earlier and the patch stops wearing a diagonal.

Select one and the hole is drawn: a dashed line to wherever its other ends are.
Nothing travels along it — the pulse is already there — which is why it is
dashed and thin and nothing moves on it.

The hop count rises on the way through, so a ring of portals ends at the same
limit as any other feedback rather than spinning inside a single tick.

## Note

| Control | Range |
| --- | --- |
| Degree | −21 to 22 |
| Octave | −1 to 8 |
| Overflow | Extend, Fold, Clamp |
| Velocity | 0–127, zero follows the line |
| Length | 0.02–4 beats |
| Ratchet | 1–8 |
| Send MIDI | on / off |
| Audible | on / off, the built-in blip |

## Voice

| Control | Range |
| --- | --- |
| Degree, Octave, Overflow | as Note |
| Wave A / B | sine, triangle, square, sawtooth |
| Octave A / B | −3 to 3 |
| Semitones A / B | −12 to 12 |
| Detune A / B | −50 to 50 cents |
| Level A / B | 0–1 |
| Cutoff | 80–12000 Hz |
| Reso | 0.1–20 |
| Env depth | 0–4 octaves |
| Attack | 0.001–2 s |
| Decay | 0.005–2 s |
| Sustain | 0–1 |
| Release | 0.005–3 s |
| Gate | 0.02–4 beats |
| Level | 0–1 |
| Voices | 1–32, oldest stolen past the limit |

## LFO

| Control | Range |
| --- | --- |
| Shape | Sine, Triangle, Ramp, Saw, Square, Random, Drift |
| Cycle | 1/16, 1/8, 1/4, 1/2, 1 bar, 2 bars, 4 bars, 8 bars |
| Phase | 0–100% of a turn |
| Depth | 0–100% |
| From / To | 0–127 each |
| Steps | 1–48 values per beat |
| Reset on pulse | on / off |
| Base ch | 1–16 |

An LFO is patched into a Param node, which sends the value. Note, Voice, Logic,
Chance and Router ignore waves; Split, Key and Param act on them.

## Param

| Control | Range |
| --- | --- |
| Scope | Node, Signal, CC |
| Target / Param | in Node scope |
| Param | Velocity, Transpose, Degree shift, in Signal scope |
| Controller | 0–127, in CC scope |
| Mode | Seq, Rand, Walk, Add |
| Values | space separated, in Seq mode |
| Amount | in Add and Walk modes |
| Min / Max | outside Seq mode |

## Key

| Control | Range |
| --- | --- |
| Mode | Set, Cycle, Rand |
| Key / Scale | in Set mode |
| Changes | `root:scale` pairs, e.g. `0:minPent 5:major` |
| Transpose | −24 to 24 semitones |
| Latch | writes the project key |
