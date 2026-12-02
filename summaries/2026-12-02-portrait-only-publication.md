# Alice portrait edit

2026-12-02, Python 3.12.3. Use one private source snapshot. Change
`visual.portraits.default.frame` from 1 to 2 in
`ambition_sprite2d_renderer/configs/review/alice.yaml`. Run the production worker
once on each input. The worker writes all four quality tiers to scratch storage.
The clock starts at worker launch. It excludes selection and store writes.

| Stage | Before, seconds | After, seconds |
| --- | ---: | ---: |
| Worker process | 181.76 | 184.21 |
| Sheet, 375 frames | 164.12 | 168.04 |
| Portraits | 16.45 | 15.12 |

The recipe kept 63 source inputs. Only the Alice config digest changed.
Of the 22 artifacts, only the four portrait PNGs changed. A separate
`portraits alice` run on the edited snapshot took 19.64 s including discovery.
Its full-quality PNG and RON matched the edited worker outputs. Other local
renders overlapped these runs. Compare multiple isolated runs before using
these times to judge a small speed change.

## Accepted sheet reuse

Publish the edited job normally after one full build has recorded its sheet
inputs. Compare with `--force` on the same edited snapshot. These wall times
include discovery, validation with the game parser, and selection in a private
store.

| Target | Normal, seconds | Forced, seconds |
| --- | ---: | ---: |
| Alice | 18.09 | 187.23 |
| Architect | 2.88 | 7.41 |

Both runs for each target selected an identical bundle with 22 artifacts and
the same source record. The four portrait PNGs changed from the original
build. A copied selection with 4,229 bundles and 25,676 historical keys
published the same edited Alice bundle in 33.98 s, including 4.30 s of history
lookup. The selected bundle for every other target stayed the same.
