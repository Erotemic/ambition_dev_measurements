# GNU-ton three-phase encounter (2026-12-09, third pass)

Headless counts only (`fight_discovery`, no render, no audio) unless noted.

## Arena, aggressor policy, 4 seeds x 120 s (after the redesign)

| seed | outcome | time | phase 1 | phase 2 | enrage |
|---|---|---|---|---|---|
| 0 | defeated | 42.0 s | 10.1 s (13 hp) | 14.3 s (17 hp) | 15.3 s (11 hp) |
| 1 | defeated | 46.4 s | 9.4 s (12 hp) | 21.4 s (19 hp) | 13.3 s (9 hp) |
| 2 | defeated | 33.7 s | 10.4 s (13 hp) | 12.2 s (17 hp) | 8.8 s (10 hp) |
| 3 | defeated | 75.1 s | 49.0 s (12 hp) | 11.9 s (18 hp) | 11.9 s (11 hp) |

All four finish (last pass: 5 of 6 in 32-78 s, different seeds and limits).
Phase 2 now holds the largest share of his health, but the aggressor
spends only 12-21 s in it: it deals damage fast. Seed 3 boards late.
`fight_discovery` reports 36-37 % dead time (no move, no threat).

## Rendered (capture_scene, Low, no audio)

The turn filmed at 1280x720 (`--boss-hp 0.73 --boss-blow 240x1`): two rain
pairs over the player and three waves of apples, the view widened to the
whole giant, both fists punching out of side lines, the seams flashing as
they snap. Before a fix in this pass the rain found no tree (the trees
observation was gated on the pattern's own rain) and opened nothing.
Not filmed: phase 2 framing in play, GNU2's anticipated entrance.

## Other measured results

- The turn's clock first stopped when the fists came loose (it advanced
  only while the arms were on): GNU2 never punched in the enrage. Fixed.
- The eureka test's 3000-frame wait was too short only because the rain is
  a weighted pick and the 3 s blows are longer; it came at frame ~2920.
- 47 GNU-ton app tests pass.
