# Kelpie combat review

Ambition content commits `777d9f124b` and `1928be3eec`, sprite renderer
commit `991292f6`, and Sandbox map commit `211481c`. The Hall placement
stood still near Scout in the baseline. The combat takes use Hard
difficulty, fixed 60 Hz, and Scout's normal inputs after the test starts.

| Test | First result |
| --- | --- |
| Stand on either side of the stamp | The hoof took 4 HP at tick 96 in both takes. |
| Let the Kelpie approach from either side | The bite took 6 HP at ticks 138 and 139. |
| Jump the stamp | Scout hit at tick 111 with 60 HP. |
| Jump the bite | Scout hit at tick 154 with 60 HP. |
| Step inside the bite, then out of the stamp | Scout hit at ticks 168 and 258. The second hit killed the Kelpie. Scout kept 60 HP. |
| Retreat into the shallows | The Kelpie swam at x 726, then stamped at x 747. It hit Scout at tick 377. |

The Medium plane take shows both counters and the Kelpie's death at
the end. In the Medium orthographic take, the raised hoof has no
contact region at tick 94. The splash and the contact region are visible
at ticks 97 and 100. Both are gone at tick 106. Five sampled poses each
for the horse, the unicorn, and the Kelpie matched the previous
renderer on the existing rows.

After the defeat, Scout left through the west exit and returned from
the Siren room. At tick 460, the room had one living Kelpie at its
start position and no active strikes. Separate takes also checked
each exit direction.
