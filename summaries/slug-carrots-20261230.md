# The Great Puppy Slug and the three carrots

A temporary test in `hobford_expedition.rs` used the fixed 60 Hz app and
normal movement, jump and upward attack inputs. The five companions came
from the expedition. The fight uses `0af883023c`. Each row is one run.

| Input | Intro ticks | Phase 1 | Phase 2 | Enrage | Seconds to zero health |
|---|---:|---:|---:|---:|---:|
| Scout goes straight to the roots | 135 | 182 | 132 | 155 | 10.07 |
| Same, with five companions | 135 | 187 | 132 | 160 | 10.23 |
| Wait 25 seconds, then cut one per phase with company | 120 | 1788 | 207 | 231 | 39.10 |
| Scout stands still with company | 120 | 4188 observed | — | — | Still fighting at 71.80 |

The clock starts when the slug wakes. With Scout still, all three carrots
stayed up and the slug kept 13 health. All five companions lived in each
group run. A blow showed the hurt pose. With the old contact rule Scout
could get stuck against a crystal. With the old meal rule a blow could
reset the bite. Both routes now finish when Scout cuts the roots.

The group cannot solve the puzzle alone. Keep companion damage unchanged.
The delay in the third run was an input choice. These runs do not measure
how long it takes a new player to find the solution.
