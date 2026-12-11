# Gram Reaper combat review

The baseline used Ambition `e5e9c81ff6` and sprite renderer `9a0636a135`.
The revised fight used Ambition `a593984cb8` and sprite renderer
`e7a7d965`. The input fixtures are at Ambition `090dfafe1e`.

Runs used the Hotel room `math_hotel_gram_reaper`, Scout, and a 60 Hz fixed
step. The drivers sent input through the normal slot controls.

| Driver | Baseline | Revised |
| --- | --- | --- |
| Approach and stand still | 45 s, no damage and no active strikes | Defeat at 22.9 s after seven scythe hits |
| Crystal-first melee | Clear at 10.03 s | Clear at 15.9 s, no damage taken, three crystal breaks |
| Charged shots | Clear at 5.98 s | 2 boss HP left at 30 s, all phases reached |

The successful revised run recorded 956 ticks. Replaying its saved input
stream gave the same observations on every tick. It took 0.23, 0.23, and
0.02 s from the start of each opening to the first successful hit. Scout
dealt 12, 13, and 9 HP in those openings. The first two approaches started
142 and 114 world units away. The phase times were 4.82 s for phase I,
5.35 s for phase II, and 2.70 s for phase III. The driver was able to
interrupt each damaging beat that it encountered. It spent 8.0 s with no
selected move or threat. That time includes the approach, formation,
phase locks, and openings to attack.

A separate phase II sequence at the 28 HP tuning let two Transpose attempts
complete. The Reaper moved 311 and 327 world units. Scout was moving during
the first transfer. The sequence also reached both strokes of Projection.
At the final tuning the ranged driver took damage from Null Space,
Projection, Edge Volley, and the scythe in phase III.

The native app opened the arena. The rendered comparison used the medium
profile and the same inputs in both builds. Sampled frames show the guard
links, the shatter, and the exposed core with the blade clear of it.
