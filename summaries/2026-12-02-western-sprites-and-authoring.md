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
