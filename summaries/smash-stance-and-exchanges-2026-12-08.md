# Smash stance and exchanges

## Reference bouts

Three rung-5 Fia–Alice bouts used the same seeds and 24 s cap as the
repeat on `526a37716100`. Contacts include guards.

| Outcome | Reference | Current |
|---|---:|---:|
| Fia contacts | 29 | 24 |
| Fia misses | 49 | 42 |
| Alice contacts | 27 | 26 |
| Alice misses | 34 | 38 |
| Damage | 288 | 284 |
| KOs | 1 | 0 |

Fia used no grabs in this sample. The old attempt after Elliptic
Curve did not recur. The check still uses delayed observations, so an
unseen crossing can change the target position. The sample does not
show if the capture forecast also rejects useful openings.

At tick 997, Press Brake started with Alice 90 px sideways and 28 px
above Fia. It missed by 4 px vertically. At tick 507, the dash attack
started with Alice 20 px sideways and 45 px above Fia. It missed by
2 px horizontally. Fia landed five first jabs, three follow-up jabs
and four Press Fits. In bout 1 she followed a jab at tick 1202 with
the second jab, a low tilt and a neutral aerial. All four made
contact. Fia did not select Set Pin. The repeat gives no evidence of
better sustained combat.

Press Fit hit at starting gaps of 74 to 108 px. It also missed several
times when Alice was almost directly below Fia. At tick 183 of bout 3,
the starting offset was 7 px across and 28 px down. The nearest
active sample was 38 px outside the side of the strike. Check the
choice of aerial when the bodies pass each other.

The existing input takes pressed forward tilt and dash attack against
a stationary sandbag at 38 and 54 px center gaps. Set Pin and Crossfeed
both made contact at both offsets.

In the hosted George mirror, seat 0 spent 105 ticks outside the room
bounds. It steered back without Excluded Middle. The planner found a
route without the special on 82 of its 83 recovery decisions. Seat 1
used Excluded Middle three times. The separate whole-match check for
use of the authored recovery remains. The second check, which required
the special from each seat that left the bounds, was removed.

## Ground motion and pose

The hosted motion run stopped Fia from 315 px/s in 30.07 px and 0.217 s.
The reference stopped in 38.08 px and 0.267 s. Resolved steering at
0.08 still reached 20.8 px/s. Forward smash traveled 35.32 px to the
first active tick. The forecast gave 32.64 px.

At 130 px/s, the new Fia walk completes 3.31 cycles per second, down
from 4.9. Alice completes 2.47. The trace sampled the same phase for
the gameplay gait and the visible locomotion clip. A Medium capture
near an opponent showed a separate `fight_walk` loop and a braking
override while Fia still traveled. The draw paths now keep the
distance-driven row while a gait sample is available. The Medium
repeat showed both bodies use the distance sample in the run and
while they brake. Alice selected `run_stop` after reaching zero
speed. Fia used her mirrored walk into idle. Check the initial foot
plant and the change in posture at rest in play.

## Actual arena

The first replay skipped new giant orders only while the scholar was
already dueling. It repeated the reference sequence. Scout boarded at
28.67 and 41.27 s. The scholar used jabs at 42.7 and 49.5 s, and the
giant began Apple Rain at 43.5 s. Scout dealt 14 damage in Phase 2.

A four-second pause after portal use still gave two boardings and
14 Phase 2 damage. Scout took 12 hits across the replay instead of 16.
The scholar started no Phase 2 attacks. Scout's second landing was
185 px lower. The pause reduced pressure and also removed the two
scholar attacks, so it was reverted.

A second change limited the scholar's sideways launch so the first
grounded hits would leave him on his shoulder. Scout boarded at the
same two times. In Phase 2, the scholar landed one jab and the giant
skipped one Apple Rain. Scout dealt 14 damage again. The replay had
31.3 s without a move or a threat, up from 28.8 s. This change was
also reverted. More time between giant actions did not give the
scholar sustained exchanges in this run.

## Reproduce

```sh
AMBITION_QUALITY_PROFILE=medium AMBITION_MATCH_REPORT_TRACE_MOVES=1 \
  target/debug/smash_cpu_report match-report 24 npc_fia --opponent npc_alice --level 5 --runs 3
AMBITION_QUALITY_PROFILE=medium target/debug/moveset_takes --characters npc_fia \
  --verbs attack_forward,attack_dash --target-offsets '38,0;54,0' --out /tmp/fia-takes.json
AMBITION_QUALITY_PROFILE=medium target/debug/fight_discovery --room gnu_ton_arena \
  --boss gnu_ton_rider --policy aggressor --aim-at-boss --use-rising-portals --seeds 1 --seconds 65
```
