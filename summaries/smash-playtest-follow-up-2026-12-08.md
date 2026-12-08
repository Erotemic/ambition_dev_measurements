# Smash playtest follow-up

## Smash charge regression

The source audit at `d14746485701` found 15 ordinary smashes with no
charge policy. They were the three smashes of Alice, Mary-O, Bob, the
PCA, and Sanic. Scout's three smashes already had an explicit policy.
The resolved host audit checked 102 bindings. It includes borrowed
movesets, the Mary-O and Sanic forms, both Oiler forms, and the Goblin
skins that use the base fighter's kit.

In the hosted input test, tap Alice's forward smash. Then hold it for
48 updates after move start and release. Start both right-stick runs
with Alice facing left and deflect the stick to the right in Smash
Attack mode. The windup clock stays fixed while the charge fraction
increases. No strike volume appears during the hold. The release keeps
the earned charge, and the right-stick strike faces right in both games.

| Mode and input | Tap damage | Held damage | Tap base launch, px/s | Held base launch, px/s |
| --- | ---: | ---: | ---: | ---: |
| Smash, flick and Attack | 13 | 17 | 124.0 | 158.3 |
| Smash, dedicated strong button | 13 | 17 | 124.0 | 158.3 |
| Smash, right stick | 13 | 17 | 124.0 | 158.3 |
| Ambition, right stick | 13 | 17 | 124.0 | 160.3 |

## Ground and air motion

Run `fighter_motion npc_alice mary_o_tall tsv` on the hosted Smash stage.
Both seats use the selected fighter. The test drives the first seat and
keeps the other seat out of its path. The before build is `13f89f3c4c`
with the added measurement fields.

| Measurement | Alice before | Alice after | Mary-O before | Mary-O after |
| --- | ---: | ---: | ---: | ---: |
| Initial dash speed, px/s | 358.5 | 358.5 | 72.2 | 366.0 |
| Run speed, px/s | 353.7 | 353.7 | 300.0 | 338.0 |
| Time to 90% run speed, s | 0.017 | 0.017 | 0.700 | 0.017 |
| Half-stick speed, px/s | 130.0 | 130.0 | 150.0 | 130.0 |
| Full-run release distance, px | 55.2 | 22.5 | 111.8 | 26.6 |
| Full-run release time to rest, s | 0.333 | 0.150 | 0.767 | 0.183 |
| Time to move back after full-run reversal, s | 0.917 | 0.150 | 0.217 | 0.183 |
| Forward travel after full-run reversal, px | 157.0 | 22.5 | 27.5 | 26.6 |
| Dash jump horizontal speed after five ticks in the air, px/s | 321.8 | 321.8 | 59.1 | 329.3 |
| Dash shield travel before rest, px | 90.9 | 33.8 | 0.0 | 49.3 |
| Held dash attack travel during the move, px | 154.2 | 55.4 | 180.8 | 77.2 |
| Full hop height, px | 110.2 | 110.2 | 141.4 | 115.9 |
| Full hop time in the air, s | 0.867 | 0.867 | 0.883 | 0.983 |
| Air acceleration, px/s² | 1111.4 | 1111.4 | 393.8 | 1100.0 |

Reset to the same start before the release and reversal trials. Hold
the stick on each run until the fighter exits initial dash and reaches
99% of run speed. Count a result only if the body stays on the platform
until the event. The earlier estimate of 206 px for Mary-O included
travel past the lip. The corrected before run uses her adventure body
on the same stage and holds the stick long enough to reach 300 px/s.

Mary-O used her adventure movement profile on the old Smash stage.
The Smash pack named the facet, but the Mary-O pack prepares her
character. The move of the facet to that pack changes the stage body.
The new run, jump carry, and brake values above are from that live body.

Alice's new ground brake also reduces normal attack travel after the
stick returns to center (55.2 to 22.5 px). Her jump squat, full and short
hops, air jump, and free air control agree with the before run. Check
how the shorter dash attacks and Mary-O's landing and shield entry feel
in a match.

## Locomotion art

Read the full-size parts of Alice and Fia before and after renderer
`46d11256`. Alice's walk cell changed from 95 to 60 ms, and her run cell
from 72 to 43 ms. Over the walk's support half, the near boot moves
back 22 sheet pixels in the old walk and 53 in the new walk. In Fia's
walk the support foot moves back 22 sheet pixels in both versions.
The old displacements between support keys were 3.5, 7.5, 7.5 and
3.5 pixels. The new displacements are 5.5 pixels per key.

The transition probe still finds an interruption in Alice's walk to
idle and in jump squat to jump. Across the run to stop transition,
the largest displacement from an arbitrary run key increased from
66 to 83 sheet pixels. The last run key's displacement decreased from
34 to 32 pixels. The walk and run cycles still use a fixed rate.

Capture Alice on the live Smash stage with the medium quality preset.
Place her at (300, 260) on tick 250, hold right from tick 260, and release
on tick 294. Take 11 frames from tick 273 with a stride of 3 ticks. The
capture shows the new run on the flat stage. The old stop clock plays
the walk at ticks 294 to 300 while the body brakes. It requests the
run-stop clip at tick 303, when the body has stopped. The new stop
clock requests the run-stop clip at tick 294 and continues the clip
as the body stops. Player and NPC pose sampling use the same clock.

## Scout and Goblin

Run `smash_cpu_report match-report 18 player_robot_v3 --opponent goblin
--runs 3` at rung 5 with seed indices 0–2. Read the medians per live
minute across both seats.

| Measurement | Prior sample | This sample |
| --- | ---: | ---: |
| Moves | 128.3 | 129.3 |
| Attack whiffs | 58.1 | 50.3 |
| Damage | 242.9 | 287.4 |

Across the three bouts, jabs made contact in 11 of 14 uses, up from
5 of 9. The report includes blocks as contacts. Goblin tried two grabs
and missed both, down from five misses in six uses. In seed 1, Goblin
landed a jab at tick 617 and a neutral aerial at tick 638. Scout still
missed a neutral aerial at tick 515 when Goblin was above the strike.
This rung does not use rollout. The result combines the shared
movement and attack selection changes with any other source changes
since the prior sample.

## Fia and Alice

Run `AMBITION_MATCH_REPORT_TRACE_MOVES=1 smash_cpu_report match-report 24
npc_fia --opponent npc_alice --runs 3` at rung 5 with seed indices 0–2.
Fia used Kickstart twice with the prior endpoint scoring sample and
zero times here. Her contacts increased from 30 to 33. Misses excluding
Kickstart increased from 30 to 45. All six of Fia's smashes missed. Her
forward aerial made contact on five of nine attempts. No bout had a KO.
The sample includes blocks as contacts. It shows more attack attempts
and does not show better sustained exchanges.

## GNU-ton

The old and new attack admission rules produced identical reports for
`fight_discovery --room gnu_ton_shoulders --policy aggressor --seconds
28 --seeds 1` with map `8ff8025`. GNU-ton chose two jabs, Scout took
four hits, and Scout dealt 17 damage.

A 60 s aggressor run in `gnu_ton_arena` timed out. Scout dealt 17
damage and took nine hits. The scholar used two jabs in the first
phase. The report attributed no damage to either jab. The fight spent
41.5 s in Phase 2, where Scout dealt 1 damage and GNU-ton used giant
patterns. The admission change needs a witness that reaches more
duel situations. The full arena still needs better exchanges with the
scholar after Phase 1.

With `--aim-at-boss`, the aggressor pursues the scholar's body. The
60 s run stayed in Phase 1 and dealt 2 damage. The old admission
rule chose a forward tilt at 3.1 s, and it became active. The new rule
chose a forward smash at the same time. The duel ended before it became
active. The giant began the next punch at 3.3 s in both runs. Neither
duel attack did damage. An attack prediction also needs the interval for
which the scholar can continue the move.
