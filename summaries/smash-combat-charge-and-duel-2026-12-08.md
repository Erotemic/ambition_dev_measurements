# Smash charge and GNU-ton's shoulder duel

## Charge inputs

`cargo test --locked -p ambition_app --test app_it -- smash_in_the_host:: --nocapture`
ran 43 hosted tests. The charge tests drive the keyboard or Bevy raw
gamepad input. During the hold, the playback time stayed fixed, charge
increased, and no strike existed. Each release spawned the intended
strike with the charge held at release.

| Fighter and input | Tap damage | Held damage | Tap base launch (px/s) | Held base launch (px/s) |
|---|---:|---:|---:|---:|
| Alice, up smash buffered during a tilt, Strong Attack | 12 | 16 | 120 | 155.60 |
| Scout, down smash, Down and B on keyboard | 12 | 18 | 130 | 190.45 |
| Mary-O, down smash from a run, right stick | 10 | 13 | 108 | 139.61 |
| Alice, forward smash, Attack, Strong Attack or right stick | 13 | 17 | 124 | 158.31 |
| Alice in Ambition, forward smash, right stick | 13 | 17 | 124 | 160.29 |

## Running smash decisions

The fighter option test gives the target 0.32 s of recovery. A moving
fighter can reach it during the 0.20–0.30 s active window. A second
hostile can close during the attack. When it does, the fighter declines
the smash. It can consider the smash again when the second hostile is
moving away. The hosted Dennis test still passes its requirement of
at least five damage against the raiders in eight seconds.

The rung-9 `whiff_drill` runs with Alice, Mary-O, and Scout chose running
normals, specials, and dash attacks in the sampled exchanges. They gave
no confirmed hit from a CPU running smash. The positive case is a test
of option selection. Verify the full sequence of approach, selection,
and contact in a live bout.

## GNU-ton

Use `fight_discovery --room gnu_ton_arena --boss gnu_ton_rider
--policy aggressor --seeds 1`. The boss selector identifies the rider
in a room with other boss components. Use `--seconds 12 --aim-at-boss`
to repeat the opening where Scout pursues GNU-ton. Before the change,
the smash at 3.1 s stopped after 0.15 s of windup. With the change,
it played a 0.32 s windup and struck for 0.07 s. Scout moved clear.
GNU-ton started two jabs later in the run and one of them dealt health
damage. Scout dealt 17 damage, up from 2. The run shows that the
scholar can complete a strike and that the player can punish him.

The 60 s run with the standard aggressor still produced the same
report as the prior run. GNU-ton started two Phase 1 jabs without a
recorded hit. The run spent 41.5 s in Phase 2, where Scout dealt one
point of damage. With direct pursuit, all 17 points of damage and all
three scholar attacks occurred in Phase 1. The direct run spent 47.2 s
in Phase 2. The conductor already exposes a floor-to-shoulder pair
for 2.05 s during a stomp. The two aggressors target hurtboxes. Run
an input replay that uses the pair and check the arrival, footing,
and duel opportunities before changing the route or the whole phase.

## Ground motion and gait

Melee source at `cf1955f4c`, `ftCo_Run_Phys`, tapers drive as speed
nears the target. Its run brake and turnaround have their own action
transitions. Ambition's travel measurements use its own ground law with
its authored dash, brake, acceleration and attack steering limits.

`fighter_motion tsv npc_alice mary_o_tall` reproduced all earlier
trajectory values to the tool's precision. Alice stopped in 22.46 px
and 0.150 s, and Mary-O in 26.64 px and 0.183 s. Reversal crossed zero
in the same number of ticks for each fighter. Both reached 130 px/s
under the 0.5 steering input. The new 0.08 input row measured zero
steady speed for both. At that input their ground friction removes
more speed per tick than their drive acceleration adds. The test feeds
the resolved steering axis into the sim, after device mapping.

The published rig's foot contact review estimates the travel that
compensates for the rearward sweep of the feet. These are rig pixels,
before the body-to-world transform. They are estimates from authored
poses. Use the resolved runtime scale and change in support position
to measure actual foot slip.

| Rig | Walk period (ms) | Walk travel (rig px) | Run period (ms) | Run travel (rig px) |
|---|---:|---:|---:|---:|
| Alice | 480 | 52.73 | 344 | 149.35 |
| Fia | 800 | 21.71 | 600 | 110.19 |

At those estimated travels, the largest residual spans were 0.39 and
0.06 rig pixels for Alice's walk and run, and 0.01 and 0.00 for Fia.
The residuals describe planted segments sampled in each clip. The game
advances the walk and run pose clocks by time. Use the same support-relative
distance and authored cycle travel for the body rig and the drawing.
Measure gameplay foot slip during partial stick, braking, turns and
the first foot plant after a gait change.

## Fia's forward smash

Fia inherited a 0.22 s windup in a 0.59 s move. At the first live tick
her published side rig shows frame 3 of 10. Her striking hand is 16 rig
pixels behind the pelvis. In frame 4, it is 36 rig pixels ahead.
The published sheet has no per-frame strike volume for this clip.
The move used the polygon's authored rectangle, which reached 54 px
from Fia's center. The baseline `moveset_takes` exercise hit a passive
Alice at 45 and 60 px on the ground and missed at 72 px.

Press Brake opens the strike at frame 4. The charge holds frame 3
and keeps the inherited full-charge multiplier. The rectangle still
reaches 54 px. It starts closer to the torso and moves upward to
cover the extended palm. Recovery is shorter, from 0.29 to 0.18 s.

Repeat with `moveset_takes --characters npc_fia --verbs smash_forward
--target npc_alice --target-offsets '45,0;60,0;72,0;45,-22'`. Both versions
hit at 45 and 60 px on the ground and at 45 px with Alice starting 22 px
above Fia. Both miss at 72 px. The fixed input sequence held the new
charge pose for less time. It released a 21-damage strike instead of 22.
The first strike was three simulation ticks earlier in the take.

In three 24 s rung-5 Fia–Alice bouts, repeat
`AMBITION_MATCH_REPORT_TRACE_MOVES=1 smash_cpu_report match-report 24
npc_fia --opponent npc_alice --runs 3`. Fia's contacts increased from
33 to 45 and misses decreased from 45 to 31. The contact count includes
guarded strikes. At tick 650 in seed 1 Fia connected with her second
jab eight ticks after the first jab began, following a dash attack.
Her two up smashes made one contact. She used Kickstart twice, both
misses. She did not choose Press Brake in these bouts. The fixed-offset
takes give the evidence for that move. The before and after bouts
include other changes to the fighter brain and game since the prior run.
