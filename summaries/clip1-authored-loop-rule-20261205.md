# Published loop rules for two tumble clips — 2026-12-05

Engine change `62bcabf9fb`. Authoring source `f07dfe3f`.

The selected Admiral bundle `19f83f572878` publishes a looping tumble.
Projectile Polygon's selected bundle `90008516933e` publishes a one-shot
tumble. For each character, the full part table and all four sheet quality
tiers carry the same rule. The 16 runtime raster files have the same bytes
as in the preceding bundles.

A native probe loaded the selected sprite library, requested each named
tumble through `CharacterAnimator`, and sampled 80 steps of 10 ms.

| Target | Sheet-clock rule | Sprite cell at 0.80 s | Landmark cell at 0.80 s |
| --- | --- | ---: | ---: |
| Pirate Admiral | Loop | 3 | 3 |
| Projectile Polygon | One-shot | 7 | 7 |

Each row has eight 70 ms cells. An explicit owner phase of 1.0 selects cell
7 in both rows. The probe ran the prepared animator and landmark sampler
without a GPU.

Verification used 24 sheet preparation and animator tests, six landmark
tests, 41 part realization tests, and 22 boss sheet tests. The 31 focused
Python publication tests passed. The targeted quality gate found no
defect or missing conversion receipt.

```sh
./scripts/regen/sprites.sh --target pirate_admiral projectile_polygon --jobs 1
./scripts/regen/quality_variants.sh --sprites-only --target pirate_admiral --target projectile_polygon --jobs 1
python3 scripts/checks/check_quality_variants_are_fresh.py --require-evidence --target pirate_admiral --target projectile_polygon
```
