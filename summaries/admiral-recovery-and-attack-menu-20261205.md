# Admiral recovery and attack menu

2026-12-05. Shipped windowless Ambition composition, recovery change
`1b17bae7f3` before merge, fixed 60 Hz simulation. The live check uses a
human seat with no input and an Admiral CPU.

## Recovery

The corner test sends the pair from a clear two-leg route toward a stage
lip. Before the fix, the command was 185.00 px/s right and 75.98 px/s up.
That direct leg intersects the platform. The fixed controller asks for
upward travel first. The regression failed before the fix and passed
after it. The fighter-brain suite passed 142 tests, with 2 ignored.

The shipped CPU recovered from both sides, kept all stocks, and resumed
ordinary control after landing. In a third run, the check reduced the
remaining lease while the rider was airborne, outside the platform lip.
The native lease expired. The fighter steered toward the stage and landed
with all stocks.

## Rung 9 mirror

Run `dev_checks::smash_cpus_damage_each_other::two_cpus_in_the_shipped_composition_damage_each_other`
with `AMBITION_DUEL_FIGHTER=npc_pirate_admiral`, `AMBITION_DUEL_RUNG=9`,
`AMBITION_RANK_TRACE=1` and `AMBITION_FIGHTER_TRACE=1`. The run passed the
damage check in 3,618 ticks, with one knockout. This is one bout at one rung.

| Seat | Grounded ticks | Running ticks on the ground | Move starts | `run_out_the_guns` starts | `jab` starts |
| --- | ---: | ---: | ---: | ---: | ---: |
| 0 | 601 | 26 | 57 | 36 | 0 |
| 1 | 493 | 19 | 42 | 30 | 0 |

Seat 1 was grounded and stationary at x = 506 during two recorded
decisions that ranked `jab`. At a 171 px gap, it ranked fourth and
`smash_forward` won. At 127 px, it ranked third and `tilt_forward` won.
The trace prints the top four admitted attacks. Instrument the full
standing offer to check how often `jab` is available at closer gaps.
