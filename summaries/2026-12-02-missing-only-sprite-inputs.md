# Missing-only sprite publication

Run three fresh processes per revision with `AMBITION_ART_PERF=1`
and `scripts/regen/sprites.sh --missing-only --target mechanical_bull
train_robber player_robot_v3 burning_flying_shark --jobs 1`.
Use `AMBITION_ART_STORE` to select a scratch store with the same
`published.json` copied to tmpfs. It lists 4,146 bundles and 37,896
runtime files under generation `d590e0d7`. The source checkout is
on virtiofs. The host uses an Intel Core i9-11900K and Python 3.12.3.

| Measure | Before `39d836eb` | After `29a04bf2` |
|---|---:|---:|
| Median wall time, seconds | 3.41 | 2.25 |
| Wall time range, seconds | 3.28–3.44 | 2.21–2.26 |
| Median process peak RSS, MiB | 447.1 | 237.1 |

Each run scheduled zero builds and preserved the selection bytes,
inode, and modification time. The before runs scanned 3,448 source
files and loaded 202,558 digest entries. The after runs skipped input
preparation and used the existing publication lock.

In a separate scratch store, a request for the selected Sanic Ring
and the missing Rescue Parcel built one target. It preserved all
ten selected runtime file records and added ten. Both bundles passed
the scoped deep check.
