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

### Train Robber game trial

The comparison library shares one physical page and keeps one private
page for each form. At each tier, the new tables keep the source part
indices, sizes, pivots, draws and other metadata. The builder checks all
source RGBA samples and one texel of adjacent samples on each side of
every rectangle. It uses the same source library for the other assets.

```sh
tools/ambition_sprite2d_renderer/.venv/bin/python scripts/measure/shared_part_pages_candidate.py \
  game/ambition_content_library/library.json /tmp/train-shared train_robber train_robber_robot
```

The selected source generation was `ff0dd58d`. The trial selected
`06667511`. Both include the same authored Frontier rooms and dialogue.
The selected file totals use the actual library members. This does not
measure the compressed installer.

| Tier | Original runtime files (bytes) | Trial runtime files (bytes) |
| --- | ---: | ---: |
| Full | 10,412,657 | 8,383,767 |
| Half | 1,534,756 | 1,098,698 |
| Quarter | 699,463 | 526,774 |
| Potato | 234,415 | 214,603 |

A Medium capture in Frontier Sprocket Row used Vulkan llvmpipe
at 960 by 540. The player stood beside the train. The normal wear
requests took effect at simulation ticks 90 and 330. Each run captured
nine frames at 60-tick intervals from tick 60 through 540. The game
selected identical animation rows and frame indices in both runs.
The maximum readback difference was two values in one 8-bit color
channel. At most 169 pixels differed in a screenshot.

```sh
AMBITION_QUALITY_PROFILE=medium xvfb-run -a target/debug/capture_scene \
  frontier_sprocket_row player /tmp/train.png 960x540 \
  --player-beside train_robber@45 --at-tick 60 --frames 9 --stride 60 --art-snapshot \
  --wear train_robber=train_robber_robot@90 --wear train_robber_robot=train_robber@330
```

Add `--library /tmp/train-shared/library.json` for the trial.

The Ultra app test used prepared GPU page identities in the normal
room and render loop. It observed several drawn frames in each
transform. Each frame used prepared pages. After each transform,
the test retired the unused form through the character asset table.
Its private page left the preparation set. The worn form kept its
prepared pages. In the trial, both forms used the same shared page
identity. The two forms together used 13,858,816 bytes instead of
21,416,960 bytes.

```sh
AMBITION_SHARED_PARTS_TEST_LIBRARY=/tmp/train-shared/library.json WGPU_BACKEND=vulkan \
  cargo test --locked -p ambition_app --test app_it \
    the_train_robbers_shared_page_lives_as_long_as_either_form -- --ignored --nocapture
```

The original app test at Ambition `4410613c3` supports the stock control
without `AMBITION_SHARED_PARTS_TEST_LIBRARY`. The trial uses Vulkan
llvmpipe. Hardware frame cost still needs a check.

### Selected Train Robber bundle

Generate the pair with `./scripts/regen/sprites.sh --target train_robber_robot`.
The normal publisher selected bundle `133da44c` in generation `0f7d9319`.
It records source inputs and products for both forms. The 20 part files
match the comparison library byte for byte. The 32 other bundle members
match the previous separate bundles, including the review images.

### Selected Mechanical Bull bundle

Run `./scripts/regen/sprites.sh --target mechanical_bull_minotaur`.
The normal publisher built both forms and selected bundle `c53a01f2` in
generation `f1a7a4e2`. The 20 part files match the comparison library
`61d15ac4` byte for byte. The other 32 products match the previous
separate bundles in `ba60c205`, including all review images.

| Tier | Separate atlas bytes in RGBA8 | Shared atlas bytes in RGBA8 | Separate runtime file bytes | Shared runtime file bytes |
| --- | ---: | ---: | ---: | ---: |
| Full | 7,434,752 | 4,493,280 | 6,247,641 | 4,939,637 |
| Half | 1,974,016 | 1,217,036 | 752,120 | 491,434 |
| Quarter | 563,200 | 350,968 | 337,020 | 244,260 |
| Potato | 70,144 | 42,032 | 130,162 | 120,048 |

At Full, the bull alone changes from 4,096,512 to 4,223,232 atlas bytes.
The minotaur alone changes from 3,338,240 to 3,334,368 bytes. The normal
Ultra app test in Frontier Livery drew successive transform frames in
both directions and found the same prepared page in both forms. When
the test retired a form, its private page left GPU preparation and the
other form kept all its pages.

The Medium scene capture used Vulkan llvmpipe at 960 by 540. It ran in
Frontier Livery at ticks 60 through 540 with stride 60. The player stood
65 world pixels beside the bull. Wear requests ran at ticks 90 and 330.
Both versions selected the same rows and frame indices. The control and
the shared trial used local libraries made from the same selection. They
differed by at most two values in an 8-bit color channel and at most 69
pixels in a frame. Another control used the normal library path. The
two control paths differed by up to 17 values at isolated pixels, so
the comparison uses the local library path in both runs.

The Asset Inspector read both 49-frame transform clips and composed
the first, middle, and final frames. Regenerating the other form reused
the selected bundle. The freshness check found zero defects and complete
conversion evidence. Hardware timing and installed package size remain
open.

## Transform bundle freshness and replay cost

Rebuild both transform pairs with two workers in an empty store. The
workspace renderer used Python 3.12.3 and Pillow 12.3.0. The Bull pair
took 137.1 s and the Train Robber pair took 257.3 s. The two workers
overlapped. Compare SHA-256 for every member with the installed selection.
All 104 runtime and review files matched across the four quality tiers.
The installed bundles now select `b7d1b3be` and `a207aaff`. The scoped
freshness check passed with complete conversion evidence. A build with
Pillow 12.2.0 produced the same bytes and a different toolchain record.

| Form | Near-share replay (s) | Source repaint inside replay (s) |
| --- | ---: | ---: |
| Mechanical Bull | 40.25 | 33.08 |
| Minotaur | 33.78 | 27.85 |
| Train Robber | 72.98 | 61.55 |
| Train Robber robot | 61.64 | 51.63 |

An isolated probe resized each supersampled source frame twice with
Lanczos. The trial cropped clear canvas to the whole output grid with six
output pixels of filter margin on each edge. It pasted the reduced crop
back into the original output dimensions. All 1,362 RGBA frames matched.
The sum of resize times was 53.89 s for the full canvas and 21.14 s for the
crop on Pillow 12.2.0. The time includes the bounds check, crop, and paste.
A separate sample of 560 generated inputs matched on Pillow 12.3.0. The
probe measured the resize step. Publication still uses the full canvas.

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

## Publication history search

The Train Robber pair publication spent 348.65 s on the history search.
It checked 25,480 bundle IDs. Of these, 25,476 belonged to other units.
The next measurement searched the same store for an unowned unit. The
store held 25,482 bundle IDs and selected generation `0f7d9319`.
Each run checked all 25,482 IDs and found zero candidates.

Run `scripts/benchmark_publication_history.py --store <store> --repeat 3`
from the sprite renderer. This uses the coordinator's normal history search.
For the baseline, call `select_reusable` from `e8afaf37` with the same store,
the `benchmark_no_such_target` unit and the default build mode. Time the
search after the process reads the selection. The host used Python 3.12.3,
12 logical CPUs and a shared virtiofs store. Filesystem cache and host load
varied between runs.

| Series | Renderer | Three search times (s) | Median (s) |
| --- | --- | ---: | ---: |
| Initial | `e8afaf37`, serial | 363.85, 30.04, 42.83 | 42.83 |
| Initial | `86962771`, eight readers | 68.01, 16.18, 9.28 | 16.18 |
| Follow-up | `e8afaf37`, serial | 48.71, 116.26, 79.55 | 79.55 |
| Follow-up | `79c162db`, adaptive | 48.32, 40.07, 39.29 | 40.07 |

Some follow-up runs overlapped. The adaptive version used eight readers
in all three shared-store runs.

On local ext4, a synthetic store with 2,049 IDs gave median search times of
50.76 ms with serial reads and 225.39 ms with eight readers. Commit
`79c162db` measures the first eight tail reads. It uses serial reads when
the sample takes less than one millisecond. This version took 53.88 ms in
the local test (50.40–60.33 ms). All three local runs used serial reads.

The parallel path issues up to 64 tail reads at a time. Both paths check
results in bundle ID order. Before reuse, a candidate must pass manifest,
recipe and payload checks. The ordinary Train Robber request checked the
current bundle in 1.02 s, with zero history reads, and kept generation
`0f7d9319`.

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
