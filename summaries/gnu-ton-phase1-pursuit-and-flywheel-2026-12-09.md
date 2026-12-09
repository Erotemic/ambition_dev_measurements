# GNU-ton Phase 1 pursuit, the buck, and Fia's Flywheel

## Setup

Source base `e6a236909a`. The local shared art selection. No renders and
no audio: all results are headless simulation counts, except the Fia
pose frames, which are chargen renders of the new row (not in-game).
Arena: `fight_discovery --room gnu_ton_arena --policy aggressor
--aim-at-boss --use-rising-portals --seconds 90 --seeds 6`. Bouts:
`smash_cpu_report match-report 40 <a> --opponent <b> --level 5 --runs 8`
with `AMBITION_MATCH_REPORT_TRACE_MOVES=1`.

## The 19 hp in one tick

Not damage. A pack data edit at 14:12:14 (Scout's Smash timing) reached
the live content watcher while the replay ran. The session restarted,
the boss entity went away with 19 hp left, and `fight_discovery` scored
the run `boss_defeated`, with the 19 hp lost in phase `?`. The log shows
`session-end` and `room-loaded` at that tick and the player back at the
spawn with full health. `fight_discovery` now ends such a run as
`session_restarted`.

## The buck and long return pairs

With every Phase 1 return pair open 4.5 s, the buck test failed. The
trace showed no portal crossing in that blow. Two defects:

- The buck volume sat over the reared back. A rising shoulder does not
  carry its rider up, so the volume overlapped the rider by 3 px. Now it
  reaches from the back at rest up past the reared back. It is also
  placed in the world (`riding_hitbox` v3, `follows_owner: false`), so a
  launch of the scholar does not carry it away.
- The walking-entry return exit hung 64 px over the shoulder, with a
  67 px half length: inside head height. With a long pair, a standing
  body straddled it and the buck volume was cut by it. It now hangs
  clear of a standing head.

## Arena (6 seeds, 90 s)

| Version | Seeds that finish | Time to finish |
|---|---:|---|
| Previous (short Phase 1 pairs), 3 seeds | 1 of 3 | 39.6 s |
| Long pairs, buck fix | 4 of 6 | 37.7-67.0 s |
| + aggressor takes sideways punch pairs | 5 of 6 | 32.3-78.5 s |

Seeds 3 and 5 of the second row boarded once and never again: the
aggressor took only a mouth overhead with an exit facing up, and the
Phase 1 punch pair's giant-side mouth faces sideways. With that fixed,
seed 5 boarded again and finished; seed 3 boarded again at 17.9 s and
stopped one hit short of Phase 2 (27 of 42 hp).

Fighter control (final row): Phase 2 5.9-13.5 s, enrage 6.8-41.5 s.
The stranded return (scholar on the floor, the player on the giant) is
exercised by a new app test: he returns through a pair, the pair is open
a second after his crossing, and the player follows him up.

## Attack carriage (rejected)

Trial: an armed attack holds the stick that keeps the travel its
admission forecast assumed (a rooted grounded move brakes; any other
move keeps its velocity, which needs a small stick in the air), before
the press and through startup and active. Eight 40 s bouts each:

| Matchup (hits / whiffs) | Neutral hold (kept) | Full carriage | Before the press only |
|---|---|---|---|
| Alice-Fia | 205 / 223 | 215 / 247 | 184 / 245 |
| Scout-Goblin | 229 / 209 | 200 / 204 | 196 / 205 |
| Scout-Goblin, runs 8-15 | 220 / 208 | - | 190 / 212 |

The neutral hold of `d0450e92` stays. A body that sheds air speed before
its aerial hits more often than one that keeps the speed the forecast
assumed, and steering during the strike corrects the forecast's error.

## Fia's Flywheel

The inherited brawler box covered her front only (to +31 px). Flywheel
is a split kick with front and rear volumes measured from the posed feet
(to +38 px and -30 px). At frame 5 and 0.40 s Fia used it half as often
and lost 21 hits; at frame 3 and 0.33 s:

| Neutral aerial | Uses | Hits | Whiffs | Median miss |
|---|---:|---:|---:|---|
| Inherited box | 35 | 24 | 11 | -18 px (behind) |
| Flywheel, frame 5 | 19 | 12 | 7 | 0 |
| Flywheel, frame 3 | 34 | 20 | 14 | -3 px |

Fia's seat: 124 / 120 before, 114 / 117 with the frame-3 Flywheel.

## Checks

GNU-ton app tests: 45 passed after a merge. The slam test and the two
apple-rain tests had failed since the Phase 2 opening stomp (`e419683299`)
moved the player before their premise; `d6b7703bad` (another session)
steps them past that stomp. They were obsolete test premises, not
encounter defects. Brain
unit tests (930 and 581) and combat port tests (37) passed. The renderer
test `test_a_generated_character_binds_to_the_humanoid_rig_and_poses`
fails with and without the Fia change.
