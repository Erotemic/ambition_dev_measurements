# Power Creep combat review

Use the five Sandbox rooms in map revision `0f9ab24`. They join
the room east of Card Shark. IV and V have a wider floor and a
wider camera view. The floor elevations match at their exits.
Scout crossed between the last two rooms in both directions.

The native tests used Hard at 60 Hz. They started with Scout near
the floor at tick 1. After that, only player inputs moved Scout.
The captures used Medium and the plane renderer. Baseline takes
used engine `d93d75d861`. Revised takes used the stride fix in
`3e31f5aad0` and the move changes in this review. The art was
regenerated from renderer tree `dd93f8eb`. The five quality checks
reported zero defects.

## Findings

The active sprite publication had old attack rows. The first
Power Creep rendered a generic windup and drew frame 4 of the
12-frame attack on the first damage tick. After publication, the
same hit at tick 92 used frame 9 of the 24-frame attack. The snap
used its own row during anticipation. The claws, jaws and arcs
supply the attack visuals.

With Scout 452 px away, V judged its running reach and started a
standing slam at tick 66. That move missed with both pulses. The
skirmisher kept its stride on the press after the fix and started
the pounce instead. The first pounce still sailed above Scout.
The rise is now shorter and the early and late regions follow
the height of the paws. The revised pounce took 18 HP at tick
134 from either facing. IV uses the same split between the rising
and descending paw regions. Its pounce took 10 HP at tick 95
from either side. IV's Thunderclap took 14 HP at tick 98 in
both directions.

V's mouth core marks the start of the breath. The bolt spawns
from the first release pose. Its cyan sprite uses the width of
the projectile's hit region. At one west start, a step away
avoided the pounce and drew a breath. The bolt left on tick 234.
A stationary Scout took 8 HP at tick 252. In a second take Scout
ran into the space under the committed path and hit at tick 297
with full health. The starting gap for the far edge of the low
discharge was 318 px. The slam missed and the discharge took
10 HP on tick 152 from each side. Scout jumped the discharge in
a separate take and landed a strike at tick 219 with full health.

## Counterplay on Hard

| Tier | Result in the west test |
| --- | --- |
| I | Scout stepped out of the snap and defeated it at tick 128 with 60 HP. |
| II | Scout jumped the rush, hit at tick 139, and finished with a light strike at tick 213 with 60 HP. |
| III | Scout crossed the rush and two twin swipes. Three heavy strikes defeated it at tick 363 with 60 HP. |
| IV | Scout ran and jumped behind Thunderclap, then hit at tick 141 with 60 HP. Scout also double jumped the wing pounce and hit at tick 160 with 60 HP. |
| V | Scout avoided the pounce and breath before a hit at tick 297 with 60 HP. A separate jump cleared the discharge. |

The IV and V tests cover individual openings. Their full fights
and a placement outside Sandbox are still open.

In the captures, I, II and III reached the death row at the
samples on ticks 128, 215 and 364. The discharge take shows the
crest rise before the floor arc, Scout above the arc at tick 154,
and V taking the return strike at the sample on tick 220.
The pounce capture shows the front paws and arc reach Scout on
the descent. In the breath counter, the bolt appears at the mouth
on the first release frame and the counter hits by tick 298.

## Publish the reviewed art

```bash
targets=(power_creep_1 power_creep_2 power_creep_3 power_creep_4 power_creep_5)
./scripts/regen/sprites.sh --target "${targets[@]}" --jobs 1
for target in "${targets[@]}"; do
  ./scripts/regen/quality_variants.sh --sprites-only --target "$target" --jobs 1
  python3 scripts/checks/check_quality_variants_are_fresh.py --target "$target"
done
```

## Replay a breath counter

```bash
AMBITION_QUALITY_PROFILE=medium target/debug/capture_scene \
  npc_review_power_creep_5 player target/storm-breath-counter.png 864x486 \
  --renderer plane --art-snapshot --player-at 500.5,472@1 \
  --at-tick 187 --frames 39 --stride 3 \
  --player-holds left@107 --player-holds none@134 \
  --player-holds right@215 --player-holds none@273 \
  --player-holds aim_right+attack@280 --player-holds none@281
```

For the pounce, stand still from the same start and capture
ticks 72–171. For the low discharge, stand at `642.5,472@1`
and capture ticks 107–197. To avoid it, jump on ticks 146–167,
hold right on ticks 148–193, and aim right and attack at tick
202.

## Replay the third tier

```bash
AMBITION_QUALITY_PROFILE=medium target/debug/capture_scene \
  npc_review_power_creep_3 player target/twin-claw-counter.png 864x486 \
  --renderer plane --art-snapshot --player-at 320,357.5@1 \
  --at-tick 80 --frames 77 --stride 4 \
  --player-holds jump@107 --player-holds right+jump@108 \
  --player-holds right@125 --player-holds none@130 \
  --player-holds aim_left+attack@147 --player-holds none@148 \
  --player-holds jump@204 --player-holds left+jump@205 \
  --player-holds left@224 --player-holds none@231 \
  --player-holds aim_right+attack@245 --player-holds none@246 \
  --player-holds jump@301 --player-holds right+jump@302 \
  --player-holds right@322 --player-holds none@331 \
  --player-holds aim_left+attack@346 --player-holds none@347
```
