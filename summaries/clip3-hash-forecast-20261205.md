# Alice's Hash Collision forecast — 2026-12-05

Ambition witness `c8df35d0d0`. The match used the selected Alice sprite
bundle `ad8765c72c90`. Its 16-cell Hash Collision track has a convex hull
in cells 6–8 and empty samples in cells 3 and 5. Alice's jab publishes a
coarse hull with no frame entries.

The headless Smash host seated two Alices. The witness recorded the CPU's
geometry-resolver calls before it started Hash Collision. The other seat
then used the ordinary down-special input with its rival at rest. The
live strike's bounds, in body-local coordinates, matched the forecast
bounds for each window.

| Beat | Source phase and cell | Source opening | Retimed opening | Live and forecast bounds in px |
| --- | --- | ---: | ---: | --- |
| First pin | 0.22866, cell 3 | 0.1500 s | 0.0800 s | (-28, 4) to (28, 28) |
| Second pin | 0.31707, cell 5 | 0.2080 s | 0.1335 s | (-28, 4) to (28, 28) |
| Launcher | 0.40549, cell 6 | 0.2660 s | 0.1870 s | (-19.32, -58.05) to (31.02, 0) |

The test-only retime moves the first active opening to 0.08 s, the last
active close to 0.27 s, and the move end to 0.90 s. Live and forecast
resolve the same source phases under both clocks. The two pins have
2 damage and use their moveset rectangles. The launcher has 10 damage
and uses the published convex hull, extended to the body center by
the shared strike rule.

Sampling at the launcher opening in gameplay seconds returned an empty
sample under both timings. Dividing the retimed opening by the selected
duration also returned an empty sample, cell 3. Alice's coarse jab hull
was identical at source phases 0 and 1.

```sh
cargo test -p ambition_app --test app_it -- \
    hash_collision_coverage::hash_forecast_and_live_strikes_use_the_same_source_samples \
    --exact --ignored --test-threads=1 --nocapture
```
