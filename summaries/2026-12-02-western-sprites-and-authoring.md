# Western sprites and authoring measurements, 2026-12-02

## Train Robber

Compare the full-tier parts from the standalone forms with the forms in sprite
renderer commit `9cb0babc`. Both forms use the part renderer in the game.

| Form | Previous atlas texels | Shared-assembly atlas texels |
| --- | ---: | ---: |
| Locomotive | 3,910,272 | 2,819,264 |
| Robot | 2,939,520 | 2,534,976 |
| Both forms | 6,849,792 | 5,354,240 |

The two forms together use 21.8% fewer atlas texels. These counts use the PNG
dimensions of the two part atlases. They exclude the transformation atlas,
the mipmaps, and memory allocated by the graphics driver.

The accepted product file totals include the draw and portrait products.
The full-tier file totals increased. The other tiers use fewer bytes.

| Form | Full previous / current | Half previous / current | Quarter previous / current | Potato previous / current |
| --- | ---: | ---: | ---: | ---: |
| Locomotive | 4,680,109 / 5,590,667 | 1,108,496 / 796,381 | 530,343 / 367,140 | 193,228 / 125,656 |
| Robot | 4,021,134 / 4,821,990 | 852,754 / 738,375 | 397,894 / 332,323 | 138,370 / 108,759 |

Each endpoint of the transform has the same pixels and ground point as the
first idle frame of its form. Both use 0.5 world px per part pixel. The Medium
captures used llvmpipe. The test used the normal Frontier conversations and
changed each body to its second form and back.

## Shared pages for the two forms

The trial used the published library generation `ff0dd58d`. It gives
each family one page for exact shared rasters and one private page for
each form. The draw tables and pivots stay with their forms. It compares
the full RGBA of each crop after packing with the original crop.

| Family | Tier | Shared crops | Two forms today (MiB) | Shared and private pages (MiB) |
| --- | --- | ---: | ---: | ---: |
| Mechanical Bull | Full | 263 | 7.090 | 4.285 |
| Mechanical Bull | Half | 263 | 1.883 | 1.161 |
| Mechanical Bull | Quarter | 263 | 0.537 | 0.335 |
| Mechanical Bull | Potato | 245 | 0.067 | 0.040 |
| Train Robber | Full | 426 | 20.425 | 13.217 |
| Train Robber | Half | 426 | 5.451 | 3.497 |
| Train Robber | Quarter | 426 | 1.541 | 1.006 |
| Train Robber | Potato | 343 | 0.173 | 0.090 |

The Full locomotive alone uses 11,277,056 bytes today and 11,285,504
bytes with the split. The robot alone goes from 10,139,904 to
10,081,280 bytes. The Bull's quadruped alone goes from 4,096,512 to
4,223,232 bytes. Its minotaur goes from 3,338,240 to 3,334,368 bytes.
Each form would need two page loads. The two Train Robber forms save
7,558,144 bytes together. These counts exclude driver overhead and
texture decode time.

Run the measurement in the sprite renderer environment. Pass the two
selected `*_parts.ron` files at one tier, with their published pages
in the same directories.

```sh
python -m ambition_sprite2d_renderer.devtools.part_page_sharing first_parts.ron second_parts.ron
```

Use Train Robber for a first game trial. Measure both the one-form
entry and the change of form that uses both. Check the draw result
and readiness during the change and when the unused form retires.

## Director preview

Measure three pairs of cold processes with the normal canonical command.
Use `canonical director --module characters/director` and an empty output
directory for each run. The host has 12 logical CPUs and 62 GiB of memory.
Other verification jobs used the host during the runs.

| Version | Median wall time | Range |
| --- | ---: | ---: |
| Before `92512130` | 20.08 s | 18.22–20.18 s |
| `92512130` | 2.71 s | 2.02–3.58 s |

The old preview measured sheet padding and hit volumes. The selected preview
measures its own pose or clip. Its canonical PNG bytes agree before and after.
The composed previews of aim, air back, jab, and tech have the same pixels
as the corresponding sheet frames inside their alpha bounds. The full target
also passed strict parity.

## Publication with no changes

Use the populated shared store with 4,116 bundles and 37,330 runtime files.
Run the scoped missing-only publication three times per version with
`AMBITION_ART_PERF=1`, `--jobs 1`, and the four targets
`mechanical_bull`, `train_robber`, `player_robot_v3`, and
`burning_flying_shark`. Each run scheduled zero builds. The old publisher
wrote an identical selection. The new publisher retains the selected file.

| Measurement | Previous median and range | Current median and range |
| --- | ---: | ---: |
| Publication stage | 87.12 s (50.80–124.91 s) | 1.62 s (1.54–2.66 s) |
| Command wall time | 117.40 s (78.99–155.32 s) | 13.81 s (13.16–21.12 s) |
| Coordinator peak RSS | 528,284 KiB | 452,064 KiB |

The accepted generation was
`6517e9d198687a6eb59918b0cd45137edb2dadd7575b13f117b17a9dbb05ad74`
for all six runs. An earlier identical rewrite triggered a content-watch
event during a Medium capture. The publication-store test checks the file
identity and modification time on the no-op path.

## Equipment and visual lineage

The accepted Pirate Admiral bundle binds 16 Roo tracks over 576 shared
frames. The largest position spread is 0.26 sheet pixels. The sword, watch,
and cord each spread at most 0.23 pixels. The atlas and the part draw
program match the comparison bundle byte for byte. Two maintained review
looks render with the archive absent. The reviewed census has 10 lineages
and 29 eras.

The Medium Scout capture exercised up, down, and back attacks with a pool
noodle in each facing. Each take contained four sampled active frames.
Each strike ID, position, half extent and action tick matched the capture
from before the pose change.

## Sprite benchmark check

The updated matrix ran one actor through the ECS case, a single view, two
views and a small render target on llvmpipe with Vulkan. All render cases
reported 584,192 bytes of Full part images and zero baked bytes. The direct
path allocated zero composition bytes. The composed path allocated 663,552
bytes across its two targets. The run records image dimensions and frame
work. Hardware memory and frame cost require the hardware matrix.
