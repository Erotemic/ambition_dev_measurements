# GNU-ton enrage fighter control and the armed-press motion

## Setup

Source base `03e2dd9277bb`. The local shared art selection (not the
isolated selection of the earlier reports). No renders and no audio: all
results are headless simulation counts. Arena: `fight_discovery --room
gnu_ton_arena --policy aggressor --aim-at-boss --use-rising-portals`.
Bouts: `smash_cpu_report match-report 40 <a> --opponent <b> --level 5`
with `AMBITION_MATCH_REPORT_TRACE_MOVES=1`. Three-run samples changed
too much between versions to compare (one move went from 17 hits to 2),
so each A/B below uses eight runs.

## Arena

| Version | Seeds | Fighter control | Boss at end | Enrage |
|---|---:|---|---|---|
| Baseline | 1 (65 s) | Phase 2 12.8 s, enrage 0 s | 3 of 42 hp | 32 s, scholar out of reach |
| Enrage gate removed | 3 (65 s) | whole enrage | dead at 31–34 s | 3–7 s; no knockback on him |
| + fighter blow response | 3 (65 s) | whole enrage | dead at 36–45 s | 6–14 s |
| + enrage at 40% hp | 3 (90 s) | Phase 2 5.5–8 s, enrage 8–19 s | dead at 32–47 s | 8–19 s |

- Baseline enrage trace: the gate `!scholar.enraged` was the only term
  that blocked the fighter. The conductor's launch then put the scholar
  at x = 57 and x = 2759 and at y = 88 before its scripted portal returns.
- Under fighter control each hit on the scholar dealt damage with no
  hitstun, hitlag or launch (`BlowResponse::Stands`, set for each boss).
  The two fighters stood on the floor and traded hits every 0.3–0.45 s.
- With `Staggers` under fighter control the scholar moves between the
  shoulders, Scout is knocked to the floor and boards again (seed 1:
  down at 36.7 s, back on the shoulders at 41.8 s).
- Fighter rung 7 instead of 5 did not change the result by itself.
- Raising the encounter to 54 hp with Phase 1 at 66% left the aggressor
  in Phase 1 for 78 s: after the first throw it made no new boarding
  attempt. That is a defect of the diagnostic policy. The final data
  keeps 42 hp and Phase 1 at 64%.
- The stranded return (scholar on the hall floor, no foe near for 1.2 s)
  did not occur: Scout followed him to the floor each time.
- Seed 2 of one run lost 19 hp in one tick at 18.0 s while the scholar
  stood at y = 609. It did not occur again after later changes; the
  cause is not known.

## Aggressor policy

A general dash and an air jump toward a target above both kept Scout
from boarding again in Phase 1. Neither is kept. Each seed now shifts
the aggressor's press timing. Final build, 90 s: seed 0 boards at
16.0 s, fighter control covers 7.1 s of Phase 2 and the whole enrage
(12.9 s), the boss falls at 39.6 s and Scout takes 11 hits. Seeds 1 and
2 stay in Phase 1: the aggressor boards through the punch pair only
with some timings.

With every Phase 1 recovery pair open 4.5 s, the aggressor followed the
scholar up and all three seeds finished (42–56 s; 11–16 hits on Scout;
fighter control 13–28 s of Phase 2 and 9–18 s of the enrage). That broke
the giant's buck: the scholar's scripted launch went through his own
open pair. Closing the pair on a blow kept the buck and removed the
route, so the final build keeps the long pair for the fighter's own
return only.

## Armed-press motion (eight runs each)

| Matchup | Without | With |
|---|---|---|
| Alice–Fia hits / whiffs | 197 / 243 | 230 / 223 |
| Alice–Fia damage per live minute (median) | 231 | 259 |
| Scout–Goblin hits / whiffs | 203 / 202 | 229 / 209 |
| Goblin hits | 33 | 51 |

## Forecast-spread admission (rejected)

Trial: admit a move when a share of the forecast interval `gap ± s` lies
in its reach, with `s = 0.5 · 700 px/s² · t_free²` (capped at 96 px) and
a required share of 0.3 to 0.6 by commitment. Eight runs each against
the fixed 24 px slack:

| Matchup | Fixed slack | Spread rule |
|---|---|---|
| Alice–Fia hits / whiffs | 230 / 223 | 196 / 234 |
| Scout–Goblin hits / whiffs | 229 / 209 | 219 / 181 |

The rule made the CPU throw less without removing Alice and Fia's misses.
Their whiffs are mostly short or behind the strike (Fia's neutral aerial:
8 of 11 with the foe about 20 px behind its box), not beyond it.

## Scout's forward aerial

Retimed in the Smash facet from 12/15/48 L14 to 7/11/36 L9. Three-run
Scout–Goblin sample: 12 hits and 3 whiffs (5 and 3 before).

## Checks

Option tests (123), fighter decision tests (150), content schema tests
(9), GNU-ton content tests (18) and Smash app tests (80, 6 ignored)
passed. GNU-ton app tests: 41 passed; the slam test and the two
apple-rain return tests fail with and without these changes.
