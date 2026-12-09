# Smash recovery, blink and fighter exchanges

## Portal technique

The Medium 768 × 432 native captures set the initial position and speed, then
pressed up and Special through match controls. Both casts opened the pair at
move start and used a 0.42 s delay before traversal. The measurements exclude
the initial position set by the fixture.

- Alice fell 120 px during the opening from the far left. She crossed between
  ticks 124 and 128 from approximately (-338, 538) to (102, 248). The deck was
  more than 410 px away horizontally. The camera moved 10 px across the 4-tick
  sample. She landed at tick 132.
- Onstage, Alice rose approximately 44 px in a short arc, dropped through the
  open portal, and landed. Support beneath the entrance determines when the
  cast needs that arc.
- GNU-ton cast near the lower right blast boundary at (950, 704) with 190 px/s
  downward speed. He traveled from (950, 712) to (526, 248) between ticks 100
  and 103 and landed by tick 109. The first capture showed a 71 px camera
  step when containment at the far right ended. Starting the cast camera
  from the last displayed center reduced that step to 25 px in the repeat.
- The hosted recovery check places Alice beyond the former nominal reach and
  GNU-ton near the lower blast boundary. It tests traversal after the delay
  and offsets the body near the rim while the link is dormant.
- In the right-side aimed take, the player pressed up, left and Special at
  tick 93 and released at tick 96. The move began after tick 100. It first
  chose the neutral exit at x = 526.5. After the input buffer kept the analog
  aim, the same press used x = 381.8. GNU-ton crossed and landed at that
  position.

## Scout

In a Medium Smash capture, Phase Shift played `blink_out` on ticks 136–142
and `blink_in` on ticks 144–162. The body crossed approximately 210 px between
142 and 144, with a 9.5 px camera step across that interval. The in-game
capture shows the digital departure and arrival effect. It has no audio track.

In the actual Ambition hub, upgraded quick blink moved Scout approximately
190 px. The camera moved 4.2 px across the two-tick crossing sample, down from
16.6 px. It moved 21.6 px in the two ticks before that sample. Check this short
anticipation in play. The hosted hub check also released the input, reversed
the direction, and observed the committed rightward crossing. The original precision capture
moved 431 px, with a 167 px camera step over three ticks across release.
The repeat preserved that travel and reduced the step to 2.4 px. The
camera moved toward the target during aim and continued through arrival.

## Ordinary attacks

Live Fia forward-air takes against Alice placed the target at relative offsets
(39, -27), (54, -22), (63, 4), and (67, 8) px before the press. The first three
registered contact. The fourth missed below the strike by 3 px. The contacts
support Press Fit as a thrust into an opponent at shoulder height or above.
Three 24 s bouts at rung 5 gave Press Fit six contacts from nine attempts.
Two misses were on the near or rear side of the strike. One had no active
strike sample with the target present. The earlier three bouts gave Press
Fit four contacts. Total damage in the repeat was 260 across both fighters,
down from 284. Sustained match quality is still open.

## GNU-ton

The first 65-second arena replay used Scout's ordinary approach, attack and
portal inputs with `--aim-at-boss --use-rising-portals`. It reproduced the two
Phase 2 boardings at 28.67 and 41.27 s, 14 Phase 2 damage, and two scholar jabs.
The handoff depended on Eureka, a beat that had not happened at either
board. The second trial used the released fists and a shoulder
engagement to identify the handoff window. Scout boarded at 28.67 and
32.50 s. Phase 2 damage fell to two, the replay observed no Phase 2 scholar
strikes, and the boss did not reach Enrage. Dead time rose from 28.8 to
45.6 s. The trial stopped the pattern that also sends orders to the giant,
so it was reverted. The giant's order clock must run during shared control
of the scholar.

## Reproduction

```sh
AMBITION_QUALITY_PROFILE=medium target/debug/capture_scene \
  --route smash_gameplay /tmp/gnu-recovery.png 768x432 --character npc_gnu_ton \
  --at-tick 91 --frames 18 --stride 3 --player-at 950,704@69:0,190 \
  --player-holds up+special@70 --player-holds none@74 --art-snapshot
AMBITION_QUALITY_PROFILE=medium target/debug/capture_scene \
  central_hub_complex player /tmp/precision.png 768x432 --character player_robot_v3 \
  --gear precision_blink_3@15 --at-tick 58 --frames 28 --stride 3 \
  --player-holds right+blink@62 --player-holds none@103 --art-snapshot
target/debug/moveset_takes --characters npc_fia --target npc_alice \
  --verbs attack_air_forward --target-offsets '39,-27;54,-22;63,4;67,8' \
  --out /tmp/fia-press-fit.json
target/debug/fight_discovery --room gnu_ton_arena --boss gnu_ton_rider \
  --policy aggressor --aim-at-boss --use-rising-portals --seeds 1 --seconds 65
```
