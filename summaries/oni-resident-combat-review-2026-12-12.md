# Oni resident combat review

Ambition baseline `aef62be08c`, reach change `10f942bcae`, revised
content `7d6c0b8a75`, and sprite renderer `8d968593`. The Hard takes
used the three residents in `hall_of_fantasy_creatures`. Scout started
close at tick 40 and provoked each resident with three melee hits.

| Resident | Gap above Scout in the first baseline strike | First hit in both facings | Scout's first return hit | Scout's win |
| --- | ---: | ---: | ---: | ---: |
| Blue Oni | 7.1 px | Tick 164, 4 HP | 182 | 263 |
| Green Oni | 9.1 px | Tick 176, 4 HP | 212 | 285 |
| Oni Gatekeeper | 12.6 px | Tick 197, 6 HP | 250 | 363 |

Scout left each win with 60 HP. An idle Scout could stand near the
Blue Oni without damage through tick 520. After provocation, the blue
one first paced across Scout without striking. The fist could reach
Scout, but the controller used a radial distance measured from
the center of the tall body. The controller now uses the full side
reach when the target is within the strike's downward reach.

Scout stepped away from the low punch and the Gatekeeper's drop.
Scout jumped the Green Oni's club and returned with a heavy strike.
The three authored moves remain on the floor. During iteration, a
hit that lifted the oni could start a generic air strike. The final
sequences use the authored punch and club moves during retaliation
and contain no generic air strikes.

The Ogre review also used the shared reach change. Scout cleared
its first club drop and landed the same heavy hit at tick 228.
Its next club hit landed six ticks earlier in the take with the
revised reach.

The Medium captures show the Blue Oni drawing its fist back, and the
club users holding the club high before they strike. The left and
right grips keep the same hand and horn details. A sample of three
frames per retained row matched across both facings. This covered
50 samples per Oni and 62 each for Ogre, Cyclops Brute, Troll Brute,
and Orc. All three Oni quality products had complete conversion evidence.

Ten samples of the Blue Oni's warning, hit, and recovery, from tick
147 through 174, matched after a six-frame local rewind. Scout and
the Oni kept the same body states and animation frames. The strike
kept its geometry and damage. The rewind gave the transient strike
entities different ECS identifiers.
