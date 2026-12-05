# Fighter shield-break clock

2026-12-05. The shield publishes one clock and occurrence for an active
break. Launch, fall, collapse, and recovery use the elapsed seconds from
the start of their beat. The common fallback uses the elapsed seconds
from the start of the break. If the sheet supplies only the fall row,
that row holds its first frame during launch and advances during fall.

The actor view regression failed before the change because the launch
request had no clock. The fixed test checks the four dedicated rows,
the fall-only sheet, the continuous dizzy fallback, and the priority of a
grab. The native shield test checks two breaks and the snapshot round
trip. The native shield, character clip, and actor view filters passed
5, 6, and 6 tests.

Two shipped Smash rounds ran with no window. A participant held the
ordinary guard input from near depletion, released it when the shield
broke, recovered, and repeated the break. George Booul's animator drew
all four dedicated rows in order on each break. The Admiral's sheet drew
dizzy with the full break age through all four beats. Both participants
showed the native occurrence and age through the renderer's sheet
animator. The check passed in 29.25 s on the shield change with the
merged base `a41aeaec2b`.

The live rollback schema matches baseline 574. The peer checksum
projection retains 205 rows. The existing move-occurrence rewind check
passed in 38.36 s.
