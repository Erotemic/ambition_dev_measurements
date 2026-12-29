# Western ship flight on four CPUs, 2026-12-29

Use the Medium profile at 960 × 540. Run `capture_scene` on CPUs 0 to 3
with a virtual display. A temporary probe requested the ship item at tick
60 and recorded ship motion and camera state on each update. Every Item
supplied the drive. Board at tick 162. Hold Attack from tick 170. For the
warp run, press Dash at tick 225. At the Little Moon, release Attack, press
Projectile twice and hold Attack again. Leave the stick at rest.

Both runs went from `frontier_belt` to `alien_moon_shelves` and back to
`frontier_high_country`. Each run crossed eight room boundaries.

| Largest change at a boundary | Normal | Warp |
| --- | ---: | ---: |
| Updates at the same position before the crossing | 3 | 6 |
| Position as a percentage of view height | 1.819% | 1.444% |
| Body height as a percentage of view height, change in percentage points | 0.006 | 0.039 |
| Speed change after conversion to distance units | <0.01% | <0.01% |

Compare the last sample in one room with the first in the next. Use the
camera centre, roll and view height for position. Use a body height of
114 units for scale. The scale does not include sprite rotation or the
minimum display size. Correct the side speed in the sky for the radius
at that height. The trace rounds velocities to two decimal places.

The count includes repeated updates during image transfer. No saved
image was black. The normal run saved 56 images at intervals of 100 ticks.
The warp run saved 461 at intervals of three ticks. These are single-view
capture results. They do not measure real-time frame rate.
