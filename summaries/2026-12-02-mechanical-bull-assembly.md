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

## Locked forefeet

Compare `f982e455` with `77e71141` by the same method. The quadruped draws
each locked forefoot as one part. The individual parts determine the floor
bounds and remain in the authored mechanism. The minotaur files match byte
for byte at all four tiers.

| Quadruped measure | Shared assembly | Locked forefeet |
|---|---:|---:|
| Full atlas, RGBA8 bytes | 4,170,240 | 4,096,512 |
| Half atlas, RGBA8 bytes | 1,128,960 | 1,085,184 |
| Quarter atlas, RGBA8 bytes | 316,160 | 311,040 |
| Potato atlas, RGBA8 bytes | 40,448 | 38,400 |
| Idle and walk draws per frame | 72 | 62 |
| Run draws per frame | 75 | 65 |

Idle, death, and all source transformation frames match in both facings.
The largest source difference above 12 channel levels covers 0.543 percent
of the visible pixels in a mirrored strike frame. Both arrival replays still
match destination idle in each facing. Both maintained lineage stills match
byte for byte.
