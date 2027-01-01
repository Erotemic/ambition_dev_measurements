# Expedition spacing in the slug pit

Sample all ten pairs of five defenders on ticks 600 through 2999 of
the expedition fight. Count a pair when its centers are less than 20
pixels apart. Count an attack when either actor has MovePlayback.

| Build | Close pairs | Close during attack | Longest run with any close pair |
| --- | --- | --- | --- |
| Before | 1872 / 24000 | 791 / 9740 | 98 ticks |
| 7b808516b2 | 1107 / 24000 | 465 / 9257 | 186 ticks |

The rear defender now leaves space for the ally ahead. Caper and
Jean-Claude were close for 186 samples. Neither attacked in these
samples. The longest run can include more than one pair.

The road check took 5518 ticks with or without the party. At least
three companions were in the same room and within 480 pixels horizontally and 270
vertically for 4026 ticks. This check removes enemies on the road.
