# Void duelist combat review

The campaign rooms are `magical_void_coliseum` and
`magical_void_wastes`. The native simulation used Hard difficulty at
60 Hz. Scout started on the floor on tick 1. After this start, only
player input moved Scout. The visual takes used Medium and the plane
renderer. The capture and probe executables use engine `c25a48bb98`.
The app compile used Ambition `0feb85e6fd` with the content changes.
The published sprite sources are from renderer `f1b137a3`.

The old lunge and collar grab both drew `attack_side`. The sword
now draws back and keeps a level point through its active frames.
The strike uses the blade region from the source pose. The collar
grab reaches with one hand, then draws it in. Both Void variants
use the pose of the related playable fighter.

The first lunge draft put the blade above standing Scout. The authoring
check found this before the final capture. The revised active poses
keep the point level at torso height through three frames.

## Swordsman

The old lunge used a box 32 pixels high. The revised region is
9.5 pixels high on the first active tick of the west approach. The
stationary test took 4 HP on tick 95 in both directions. The west
jump cleared the lunge. Scout hit at tick 99 with full health and
defeated the swordsman at tick 265 with 54 of 60 HP. A separate
sword attack dealt 6 HP at tick 234.

The west capture shows the blade level at tick 94, contact before
tick 96, and the end of the active region before tick 110. The hit
effect is at the point of contact on Scout. The render replay needed
an earlier jump than the headless replay. Scout landed the aerial
counter at tick 99. The last heavy strike defeated the swordsman by
the sample at tick 264.

```bash
AMBITION_REVIEW_PLACE_AT=1 AMBITION_REVIEW_END_AT=325 \
  target/debug/examples/oni_combat_probe magical_void_coliseum \
  void_pointed_polygon -74 0 jump:75:86 right:78:89 atkdown:95 \
  atkleft:149 left:200:241 atkleft:244
AMBITION_QUALITY_PROFILE=medium target/debug/capture_scene \
  magical_void_coliseum player target/void-lunge-counter.png 864x486 \
  --renderer plane --art-snapshot --player-at 626,1192@1 \
  --at-tick 69 --frames 77 --stride 3 \
  --player-holds jump@72 --player-holds jump+right@78 \
  --player-holds right@87 --player-holds none@90 \
  --player-holds aim_up+attack@95 --player-holds none@96 \
  --player-holds aim_left+attack@149 --player-holds none@150 \
  --player-holds left@200 --player-holds none@242 \
  --player-holds aim_left+attack@244 --player-holds none@245
```

## Brawler

The Wastes capture shows the collar row on sampled ticks 46–70.
Scout steps back at tick 49 and starts a heavy strike at tick 58.
The strike hits at tick 75. A light strike at tick 142 and a second
heavy strike at tick 205 finish the fight with 60 of 60 HP.
The stationary tests showed contact from the other brawler attacks.
The collar grab did not hold Scout in these tests.

The Coliseum shows the collar grab facing east. A separate controlled
take in the Sandbox used each Void fighter's forward special. The
swordsman and brawler both used the new pose when facing east.

```bash
AMBITION_REVIEW_PLACE_AT=1 AMBITION_REVIEW_END_AT=325 \
  target/debug/examples/oni_combat_probe magical_void_wastes \
  void_pugnacious_polygon -84 0 left:49:55 atkright:58 \
  right:108:139 atkright:140 right:171:183 atkright:188
AMBITION_QUALITY_PROFILE=medium target/debug/capture_scene \
  magical_void_wastes player target/void-collar-counter.png 864x486 \
  --renderer plane --art-snapshot --player-at 1596,552@1 \
  --at-tick 40 --frames 25 --stride 2 \
  --player-holds left@49 --player-holds none@56 \
  --player-holds aim_right+attack@58 --player-holds none@59
```

## AI Slop

Standing Scout lost 2 HP on contact at tick 23 in both Stardune Road
and Starless Hollow. Scout killed the heap with one light strike at
tick 11 at full health. In a separate approach, Scout jumped from
92 pixels away and cleared the body. The contact take shows Scout
against the heap, below the waving hand.
