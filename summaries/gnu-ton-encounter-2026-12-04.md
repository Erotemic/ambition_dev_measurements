# GNU-ton phase 1 playtest

The `fight_discovery` headless tool ran `gnu_ton_shoulders` with the
`aggressor` policy, seed 0, and a limit of 75 seconds. The policy drove the
player from the room entrance with the standard input and health rules.

The run took six hits and reduced the scholar's health from 42 to 38. Two
hearts of damage came from the air and two from raised ground. It stayed
in phase 1 until the time limit. The record contains 20 portal punch beats
and one kick, from the opening demonstration.

The phase 1 table required the player to be near the scholar to select a
kick. That test used the distance to the scholar on the giant's shoulders.
The phase 1 table now lets the conductor choose the kick and its outlet
from the target's position. The first demonstration teaches the hammer
return route.

## Encounter verification

The assembled app ran 44 encounter tests with one test thread. The result
was 42 passed and two skipped. The run took 919 seconds. Its maximum
resident set size was 2,454,040 KiB. A separate earlier run passed the
opt-in prelude test. The other skipped test prints a motion trace.

The tests observed the same apple enter and leave its portal pair, then a
player take the return path to a tree platform. They also observed GNU-ton
cross between giants, and the player follow him through a shoulder pair.
An additional test passed the GNU2 entrance and crossing in the Science room.
The rollback tests checked fist ownership, hits, and the identity of a
punch pair after a rewind. The tests set up phase and player positions for
these checks. The standard-health playtest ended in phase 1.

## Arena parity and portal recovery

The Hall of Bosses and Science arenas have the same 64 one-way collision
cells. The Hall uses the three trees and nine apple placements from Science.
An apple and a player passed through the rain pair in each room.

GNU2's entrance left its separately posed fists below the arena floor.
The conductor now stows the fists with the host for the entrance. In both
rooms, the test observed an armed fist in its punch aperture and a hit on
the player from that fist. It then observed the scholar cross to GNU2.

After knockback and after Eureka, the tests observed the scholar cross
a portal and land on a shoulder. The earlier training hammer, shoulder
pursuit, retry and portal rewind tests also passed in this run. The two GNU2
tests took 95 seconds. The eight other encounter tests took 328 seconds.
