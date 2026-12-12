# Brute Family combat review

Ambition baseline `5e772cf608`, revised content `fdd3b8dde8`, and sprite
renderer `0a67e1b5`. The Hard takes used the Cyclops Brute and Troll
Brute residents in `hall_of_fantasy_creatures`. Scout started near each
resident at tick 40 and provoked it with three attacks.

| Resident | First hit in both facings | First return hit | Scout's win |
| --- | ---: | ---: | ---: |
| Cyclops Brute | Tick 209, 6 HP | 254 | 483 |
| Troll Brute | Tick 191, 4 HP | 209 | 465 |

In the baseline, the Cyclops attack region ended 29.64 px above
Scout's hurt region. The Troll paced near Scout without a strike.
Scout kept 60 HP through tick 520 in both baseline takes.

The residents now step back to give their strikes space. The
Cyclops raises its club overhead and brings the stone head down
to Scout's height. The Troll pulls a hand back, then rakes.
The reach check uses the low-strike rule from `10f942bcae`.
An idle Scout could stand next to the Troll without damage through
tick 520.

Scout stepped out of the club drop and returned for a heavy
strike during recovery. Scout jumped the rake and returned for a
light strike during recovery. Both full fights ended with 60 HP.
The Medium contact captures show the stone and hand at the hit
region. The club warning and the Troll's drawn-back arm remain
visible when Scout stands close.

The two body boxes matched their baseline values. Three frames per
retained row matched in both facings. The sampled rows gave 50
matches per Brute Family variant and 62 each for the three Oni,
Ogre, and Orc. Both quality products had complete conversion
evidence.
