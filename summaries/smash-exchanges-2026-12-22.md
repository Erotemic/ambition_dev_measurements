# Smash exchanges on 2026-12-22

Use the Medium preset and the shipped host. For the CPU matches, repeat
the [flat stage setup](smash-cpu-2026-12-21.md#setup) with the default
seed and no manual input. Time starts when the opening releases the seats.
The checkout had other work in progress. The first run preceded the
combat changes below. The times describe these runs only.

## Special turn and shot control

Record the attack, facing, position and damage of each seat per tick.
Record the stick with `ActorControlFrame::steer_axis`. The movement axes
alone can be zero during an attack. Track each spawned module entity
from release to removal. Count an apparent hit if the opponent gains the
shot's damage in the first two ticks after its last sample. Exclude
expired shots and shots without two more ticks. A simultaneous strike
can make this count inaccurate. Use this check in the duel only.

In the first duel the Director won with two stocks at tick 11240.
He started Train of Thought 98 times and Chekhov's Gun 61 times.
Of 96 complete bolt tracks, 70 expired and 18 ended with an 8 point
hit. Of 57 seeker tracks, 36 expired and 19 ended with a 7 point hit.
The Director won the first four-way match with one stock at tick 9948.
He started the two moves 66 and 37 times in the crowd.

For a short ladder comparison, repeat the first 300 ticks of the duel
at levels 3 and 9. The first Director action samples used observations 0.37 s
and 0.13 s old. Use the same delayed data for guidance.

Repeat the first 435 ticks of the duel. At tick 293 the Director faced
right and started Chekhov's Gun. The Officer was on his right. At tick
297 the Director pushed right. The special turn reversed his drift
and the seeker went left. At ticks 388 and 392 the same sequence
turned Train of Thought away from the Officer. Check the sign of
the stick and the remaining turn ticks before checking the aim.

With `c5ee32ea69` the Officer won the duel at tick 11224 with one
stock. The Director won the four-way match at tick 10381 with two
stocks. In the duel, 61 of 97 complete bolt tracks expired and 25
ended with an 8 point hit. For seekers, 18 of 59 expired and 33 ended
with a 7 point hit. These are single runs. The matches diverged after
the input change.

### Opening minute

Use ticks 0 through 3599. At release, count the Officer behind the
shot if he is more than 20 px behind the muzzle along the firing axis.
Include both kinds of shot. A target can cross the muzzle during
startup. A count alone cannot prove an input error.

For the four-way match, sample the delayed view on each attack,
special, dodge or jump press. Count each seat once per tick. Compare
`fighter_target` with `nearest_hostile`. In the table, the count
before the slash gives the number of samples with a different target.

| Run | Behind in duel | Director | Officer | Medic | Performer |
| --- | ---: | ---: | ---: | ---: | ---: |
| Initial | 27 / 52 | 20 / 281 | 37 / 471 | 25 / 293 | 25 / 359 |
| Forward input and guidance | 7 / 52 | 16 / 277 | 27 / 453 | 27 / 328 | 9 / 407 |
| With turn limit | 10 / 56 | 11 / 311 | 23 / 508 | 21 / 324 | 11 / 357 |

With `3bbf57bd48`, the CPU checks the turn arc before it selects a
bolt. In the duel, 11 of 29 complete bolt tracks ended in matching
damage. Before this check, 7 of 33 did. Expirations fell from 22 to
15. The seeker had 14 apparent hits in each minute, from 17 complete
tracks before and 26 after. Target changes and motion during startup
can still cause misses. Do not use a single seed to tune damage.

At tick 23 in the second four-way match, the Performer saw the
Officer as the nearest target and selected him. At tick 40 the
Officer was still nearest with 0.04 s of active attack left. She
selected the Medic with 0.33 s of hitstun left. The observation
was 0.18 s old. A target change does not guarantee a hit.

## Player moves

Start a live round. Stop the other brains. Allow 60 ticks to settle.
Put the fighter at x = 310. Put the target on the right and face
the fighters toward each other. Press on tick 3.

- Medic against the Officer. Hold guard from the start of the settle
  time. At 52 px, the old needle hit on tick 13 for 4 damage. The
  Officer could not move for one second. With `f708c6cf49`, hits at
  52 and 94 px caused shield stun and no damage. At tick 14 the
  Officer had 0.03 s of shield stun in both trials.
- Officer against PCA and Oiler against the Director. At 32 px, grab
  and hold back from ticks 52 to 60. Both suplexes hit on tick 71
  for 9 damage. Review the lift with the Director and the Goblin.
  Use grounded target offsets (32, −9) and (38, 10) respectively
  in the move viewer. For the Goblin use the Officer. Hold back
  from action tick 24 for the Goblin and 49 for the Director.
- PCA against the Medic at 145 px. The field missed. It ended at
  tick 78. The last 15 ticks are recovery. At 110 px the marked
  grid turned and closed without contact in the Medium capture.
  In the viewer, place the Officer at (112, −7). Ask for neutral
  special at action tick 38. The pistol fired at tick 58. PCA took
  7 damage and left the move on tick 64. The sound trace gave one
  pistol cue and one hit cue.

### Charged smashes

Seat the Officer, Medic, Performer and Director. Put the last two
at x = 145 and 500. Hold attack through tick 94. To test the other
form, use down special and let 90 ticks elapse before placement.
Each cell gives the first hit tick and damage. Both forms missed
at the longer distance. These are sample distances, not exact limits.

| Attack | Hit gap (px) | Miss gap (px) | Normal | Buff |
| --- | ---: | ---: | ---: | ---: |
| Forward | 75 | 115 | 79 / 28 | 82 / 35 |
| Up | 40 | 89 | 75 / 26 | 79 / 32 |
| Down | 62 | 108 | 74 / 23 | 78 / 28 |

## Rides

Use the Director at 201 px. Call the ride at ticks 3 and 112. Use
the reverse direction for the second car. Press jump eight ticks
after the first update that reports a mount. Each rider left twice
with one air jump in reserve.

| Ride | First mount and exit | Second mount and exit |
| --- | --- | --- |
| Car | 10, 19 | 119, 128 |
| Chicken | 10, 19 | 119, 128 |
| Shark | 30, 39 | 139, 148 |

In separate trials put a 55 damage strike at the rider's center
instead of the jump. The Officer and Medic lost the ride at tick 18.
The Admiral lost it at tick 38. A strike at the mount center can
also touch the rider. The car trial separated the two. The Officer
was off at tick 24 with no damage. The shark stayed under the
Admiral when the strike missed the rider.

## Ambition room

Use the [resident trial](survey-fighter-trials-2026-12-20.md) in
`switch_lab`. Use a level 5 fighter and seed 157. Give the resident
the catalog abilities. Repeat with shield, dodge and grab enabled.
Put the player at x = 550 and the resident at 550 minus the gap.
Run 180 ticks. Press attack on ticks 20, 70, 120 and 170.

| Resident | Gap (px) | Damage to player | Damage with all three abilities | Guard ticks with all three |
| --- | ---: | ---: | ---: | ---: |
| Alice | 42 | 25 | 27 | 5 |
| Alice | −125 | 4 | 10 | 5 |
| Bob | 42 | 23 | 23 | 5 |
| Bob | −125 | 24 | 24 | 0 |

With a guard request on the player for the first 120 ticks, both
residents used a running grab, pummel and throw from each side.
The first grab started at ticks 30 and 44 for Alice and 38 and 47
for Bob. The sample does not justify a change to resident defaults.
