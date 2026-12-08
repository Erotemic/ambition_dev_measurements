# Smash ground motion and shoulder access

## Fighter exchanges

The first run used the shared ground coasting and the rooted attack
forecast. It preceded the distance gait change and the explicit exclusion
for moves that use timed impulses or holds. The two versions played three
rung-5 Fia–Alice bouts with the same seed series and a 24 s cap.

The final repeat included the grounded anti-air contact windows,
guard release, and the CPU charge budget. It preceded the new Fia
stride.

| Move results | Previous | Ground forecast | Final repeat |
|---|---:|---:|---:|
| Fia contacts, including guards | 45 | 38 | 24 |
| Fia misses | 31 | 25 | 41 |
| Alice contacts, including guards | 12 | 21 | 29 |
| Alice misses | 34 | 23 | 27 |
| Total damage | 320 | 299 | 335 |
| KOs | 1 | 2 | 0 |

Fia's Press Brake appeared once in the new sample. In run 2 at tick 392,
Alice was 29 px left of Fia and 138 px above her at move start. The nearest
active sample missed by 96 px along the strike axis. Several other
exchanges show vertical or side errors. At tick 572 in run 1, Fia opened
a dash attack with Alice 61 px away and 71 px above. Fia's air forward
connected at gaps of 74, 47, and 65 px in two of these bouts. The air
forward supports the approach. The dash attack and Press Brake need
work on when to commit. This sample shows more even exchanges between
the two fighters. It does not establish an improvement in Fia's own
contacts. In the final repeat, Fia missed four grabs and the trace
placed one of their starts 213 px away at tick 148 of run 1. The
latest three bouts give no evidence that the new forecasts improved
sustained fighting.

A repeat with strict contact windows for planted grabs gave Fia
25 contacts and 40 misses. Alice stayed at 29 and 27. Fia missed three
grabs, including the same 213 px attempt. Alice was also 149 px above
Fia when the live grab started. Alice started Elliptic Curve six ticks
before the grab. The move opens its portal at 0.07 s. The planted check
uses the led observation, which can still describe a grounded pose
from before that move. A larger grab would not address this result.

The three bouts on `47c78a9f84` included the neutral hop change. Fia
recorded 29 contacts and 49 misses. Alice had 27 contacts and 34 misses.
The total damage was 288, with one KO. Press Brake did not start. In
run 0, Fia grabbed Alice from 57 px at tick 1209 and threw her up at
tick 1238. The contact and follow-up worked in that exchange. The
sample as a whole still had more misses and less damage than the
previous reference set.

The 16 s rung-9 drill with Fia throwing down smash once Alice was within
140 px recorded 14 swings and one punish. Alice made running decisions
for a special and a dash attack. One Time Pad hit for 13 during a later
Fia windup from a stationary start. At tick 462 Alice used Side Channel
from a stand and missed. There was no confirmed running smash contact in
this drill.

In a 20 s rung-9 drill, Scout threw forward smash at Mary-O inside a
185 px center gap. Mary-O ran from x316 to x388. At tick 958 she pressed
Shell Kick at a 92.6 px gap, the first observed running smash in these
drills. Scout interrupted the windup. The CPU charge budget set a
minimum partial charge even when the foe could act before the strike.
It also priced time to the charge pose in place of time to the first
strike. The production change reserves the rest of the windup and taps
when the opening leaves no time to hold.

Commands

```sh
AMBITION_MATCH_REPORT_TRACE_MOVES=1 target/debug/smash_cpu_report match-report 24 npc_fia --opponent npc_alice --runs 3
AMBITION_MATCH_REPORT_TRACE_MOVES=1 AMBITION_FIGHTER_TRACE=1 target/debug/whiff_drill --whiffer npc_fia --verb smash_down --cpu npc_alice --level 9 --rest-ticks 0 --press-gap 140 --seconds 16
AMBITION_MATCH_REPORT_TRACE_MOVES=1 AMBITION_FIGHTER_TRACE=1 target/debug/whiff_drill --whiffer player_robot_v3 --verb smash_forward --cpu mary_o_tall --level 9 --rest-ticks 0 --press-gap 185 --seconds 20
```

## Gait publication

The renderer measures travel from the steps that keep a foot on the
ground. The four generated loops all start at the near foot's contact.

| Fighter | Walk, sheet px/cycle | Run, sheet px/cycle |
|---|---:|---:|
| Alice | 105.46 | 298.69 |
| Fia, first publication | 43.41 | 220.39 |
| Fia, longer stride | 94.66 | 253.44 |

The sheet's render scale is 2 for these rigs. The gameplay scale is
resolved on the body. The metadata has the same values in the full and
reduced quality products. Both regenerated products passed the quality
freshness check. The focused renderer test run passed 25 tests.

## Full GNU-ton encounter

In the real arena, Scout aimed at GNU-ton and used ordinary steer and
jump inputs to reach a rising portal when one was available. This
diagnostic does not place Scout on the shoulders.

Before the entrance change, Scout took another portal at 6.78 s in
Phase 1. Its exit at (1203, 651) carried a downward speed of 1380 px/s.
Scout landed at (1216, 762) at 6.87 s. GNU-ton tried two jabs after this.

In Phase 2, five stomp portals opened. Scout tried to reach all five
and entered none. The first three openings that the driver saw were
438, 435 and 353 px away along the floor. Each portal lasts 2.05 s
including the opening and closing motion. There were no Phase 2
scholar attacks and no damage to the boss in the 52.2 s spent in that
phase. The approach itself consumed much of the access window. This
limits what the replay says about the scholar's fighting policy.

The entrance now opens about 96 px outward from the stomp target,
subject to the arena bounds. The wave still starts at the giant's foot.
The exit opens over a usable ledge on the giant that carries the
scholar. The previous exit used the escort's saddle when it was
present, even while GNU-ton was on the other giant.

The repeat kept this entrance about 95 px from Scout at each first
approach. Scout took seven hits for the full run, down from eight.
He still crossed no Phase 2 portal and GNU-ton started no Phase 2
scholar attack. The next trace recorded nine jumps across three openings.
On the first approach Scout jumped from center y1224 and peaked at y1141.
The aperture center was y1136. His center never crossed the plane,
even with jump held and x within 4 px of the opening. The next
experiment lowers the opening from 112 to 84 px above the floor.

With the lower entrance, Scout transferred nine times and returned
through the upper opening on each attempt. The round trip took about
0.28 s after the first transfer. GNU-ton attempted one up tilt in those
brief visits. The scholar lost no health during Phase 2.

The route now uses the existing close-on-use policy. In the 65 s repeat,
Scout took both Phase 2 routes with normal steer and jump inputs. The
first crossing at 28.67 s carried him from (892, 1164) to (994, 642) at
(-62, -330) px/s. He landed at (1025, 574) at 29.30 s. The second pass
started at 41.27 s, and Scout landed at (1198, 574) at 41.83 s. There was
no return transfer. Scout recorded six boss hits between 42.53 and
50.00 s in the air or on raised ground. GNU-ton threw jabs at 42.7 and
49.5 s. The giant started Apple Rain at 43.5 s.

Scout dealt 14 damage during Phase 2 and brought the fight to Enrage.
Before the access changes, he dealt zero in Phase 2. For the full run,
Scout took 16 hits, up from seven with the higher near entrance. The
fight passed from 42 to 10 boss health. It reached the time cap. This
shows two opportunities for the scholar to fight, with gaps between
them. The conductor still chooses rolls, approach speed, dash attacks,
and shoulder hops. Review how the giant and scholar share combat time.

## Hosted ground movement

The host drove resolved steering at 60 Hz. Alice, Mary-O and Fia all
settled at the speeds in this table through three-quarter stick. Alice
and Mary-O previously stood still at 0.08.

| Resolved stick | Speed, px/s |
|---:|---:|
| 0.04 | 10.4 |
| 0.08 | 20.8 |
| 0.10 | 26.0 |
| 0.12 | 31.2 |
| 0.25 | 65.0 |
| 0.50 | 130.0 |
| 0.75 | 195.0 |

| Fighter | Full run, px/s | Stop distance, px | Time to rest, s | First reverse step, s |
|---|---:|---:|---:|---:|
| Alice | 353.7 | 22.46 | 0.150 | 0.150 |
| Mary-O | 338.0 | 24.45 | 0.167 | 0.167 |
| Fia | 315.0 | 38.08 | 0.267 | 0.267 |

A tapped forward smash from a run held forward steer through the
windup. The continuous estimate uses the starting speed, authored
impulse and ground brake. The live test observes the first active tick.

| Fighter | First active tick | Live travel, px | Forecast, px |
|---|---:|---:|---:|
| Alice | 15 | 28.35 | 25.32 |
| Mary-O | 10 | 30.08 | 27.20 |
| Fia | 14 | 42.66 | 40.29 |

The game integrates in ticks. The continuous forecast was short by
2.37 to 3.03 px. Linear travel at the initial speed would instead
give 88.43 px for Alice's windup.

The pose trace used the same clock for a gait row and its rendered
clip on Alice and Fia. Before the stride change, Fia's 130 px/s walk
advanced 0.142 s per tick on a 0.8 s animation loop. That is 10.7 gait
cycles per second. The authoring review increased her walk from 43.41
to 94.66 sheet px per cycle, and her run from 220.39 to 253.44.
The near and far foot travel estimates still agree. The scan
reports 0.089 rig px RMS drift for the new planted walk and zero
for the new planted run. The hosted repeat now advances 0.065 s per
tick at 130 px/s. It uses the same phase in motion geometry and in the
visible gait, then selects the run stop on release. Review the loop seam,
the first planted foot, and the transition at game scale.

The repeat Mary-O punish drill after the charge budget change
did not select Shell Kick. It recorded three punishes in 14 swings.
With Scout at 75 starting damage, Mary-O landed a Fireball she started
while running. She also landed a Shell Kick that she started out of
the initial dash, before the running flag was set. Alice landed One
Time Pad for 13 damage after starting it while running toward Bob.
A running-smash hit after the initial dash is still open.

On `47c78a9f84`, Mary-O punished three of Scout's nine whiffs and
Alice punished five of Mary-O's 14 whiffs. Alice started One Time Pad
from a run at ticks 24 and 164. The hits dealt 13 and 12 damage at
0.05 and 0.10 s after the end of Mary-O's active window. Neither drill
recorded a running smash. In a shorter ranked repeat, Mary-O saw Scout
in recovery during eight grounded run decisions. No attack was selected
on those decisions. Check decision timing and the predicted openings
before adjusting smash scores.

```sh
AMBITION_QUALITY_PROFILE=medium AMBITION_FIGHTER_TRACE_GAIT=1 target/debug/fighter_motion tsv npc_alice mary_o_tall npc_fia
AMBITION_QUALITY_PROFILE=medium target/debug/fight_discovery --room gnu_ton_arena --boss gnu_ton_rider --policy aggressor --aim-at-boss --use-rising-portals --seeds 1 --seconds 65
```
