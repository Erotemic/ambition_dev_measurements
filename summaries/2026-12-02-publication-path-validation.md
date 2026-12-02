# Sprite publication path validation

2026-12-02, Python 3.12.3. Use a temporary copy of selection `d6ea64a46c2b` with 4,229
bundles and 38,326 runtime files. Run the publication command with `--missing-only
--jobs 1 --target mechanical_bull train_robber player_robot_v3 burning_flying_shark`.
Alternate the previous and current path validators in separate processes on the
same checkout. Each command builds zero targets.

| Time | Previous validator, seconds | Current validator, seconds |
| --- | ---: | ---: |
| Command wall time | 2.12, 2.11, 2.10 | 1.63, 1.65, 1.60 |
| Publication stage | 0.402, 0.406, 0.397 | 0.149, 0.163, 0.156 |
| Path validation under cProfile, 153,305 calls per run | 1.733 | 0.082 |

Median wall time fell 23%, and median publication time fell 61%. The selection
kept its SHA-256 digest, inode, and modification time. The validators agreed on
all 99,272 path checks, including every logical and member path in the selection.
