# Standalone sprite rotation

2026-12-02, Python 3.12.3. Use private source snapshots and stores. Force one
publication per version and target with one worker. The commands include
full-quality output, all quality tiers, and validation with the game parser.
Other local work overlapped some runs.

| Target | Previous wall time, seconds | Trimmed rotation wall time, seconds |
| --- | ---: | ---: |
| Alice | 182.70 | 80.49 |
| Architect | 7.09 | 5.11 |
| Robot | 18.26 | 13.63 |

All 66 artifacts matched by SHA-256 and passed deep verification. Alice's
on-demand paint during near-part replay went from 99.72 to 33.26 s. The
worker's peak RSS went from 380 to 341 MiB. The new rotation keeps the
original sampling origin. All 7,200 randomized comparisons matched.

Recording and painting every frame in one pass took 184.41 s for Alice.
That trial increased peak worker RSS to 398 MiB and changed 14 of Architect's
artifacts. The renderer keeps painting references on demand.
