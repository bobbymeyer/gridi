# limits

Past these, Gridi drops what it cannot carry and says so in a banner.

| Limit | Ceiling |
| --- | --- |
| Scheduler events | 2000 per tick, 8000 per second sustained |
| MIDI messages | 2000 per second, per device |
| Sounding voices | 64 across the patch |
| Patch size | 400 nodes, 800 lines |

Repeated overloads stop the transport. Note-offs and clock are never dropped.
