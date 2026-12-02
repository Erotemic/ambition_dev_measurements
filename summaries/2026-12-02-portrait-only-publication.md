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
