# Mechanical Bull shared assembly

Compare renderer `ea530928` with `f982e455`. Build `mechanical_bull` and
`mechanical_bull_minotaur` with `scripts/regen/sprites.sh --resolve-layout`.
Count draws in the Full `_parts.ron` files. Multiply the area of each part
atlas page by four for the RGBA8 byte count. The byte count excludes GPU
allocation overhead. The draw count comes from the clips before GPU batching.

| Form and measure | Before | Shared assembly |
|---|---:|---:|
| Quadruped Full atlas, bytes | 6,155,776 | 4,170,240 |
| Quadruped Half atlas, bytes | 1,638,912 | 1,128,960 |
| Quadruped idle and walk draws per frame | 48 | 72 |
| Quadruped run draws per frame | 51 | 75 |
| Quadruped transform, peak draws per frame | 84 | 84 |
| Minotaur Full atlas, bytes | 3,338,240 | 3,338,240 |
| Minotaur idle and walk draws per frame | 82 | 82 |

The folded pose omits twelve covered fittings. Paint with and without those
fittings matched for every quadruped action frame in both facings. Full part
replay matched the last arrival frame to the first idle frame on both forms
in both facings. The smaller atlas accompanies an increase in steady quadruped
draws. Hardware frame time remains unmeasured.
