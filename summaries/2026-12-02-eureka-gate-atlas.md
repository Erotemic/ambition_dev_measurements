# Eureka Gate Court ring atlas

The installed game switched from Ultra to Potato in Eureka Gate Court.
Vulkan used llvmpipe. The test kept the same ring entity and checked the
page used by its sprite after each update. The replacement pages had GPU
preparation stamps when the sprite switched. The old pages retired.

```sh
WGPU_BACKEND=vulkan cargo test --locked -p ambition_app --test app_it \
  eureka_gate_keeps_drawable_pages_during_a_quality_change -- --ignored --nocapture
```

| Profile | Pages | RGBA bytes | MiB |
| --- | ---: | ---: | ---: |
| Ultra | 4 | 161,435,320 | 153.96 |
| Potato | 1 | 738,000 | 0.70 |

These counts use each prepared image's width and height at four bytes per
texel. The selected publication has a Half ring with one 45,071,072-byte
page. The counts describe the texture payload. Driver allocation and
frame time require separate measurements.

## Ring authoring time

The renderer keeps one shaded band, two rims, and the cropped glyph masks
while it paints the ring. These inputs use 36.85 MiB of authoring memory.
The glyph masks use 101,172 of those bytes.

One process per revision called `render_ring_frame` for all 38 frames
three times. This measure includes RGBA hashing. It excludes atlas packing
and PNG writes. The CPU was an Intel i9-11900K, with Python 3.12.3.

| Revision | First run (s) | Second run (s) | Third run (s) | Median (s) |
| --- | ---: | ---: | ---: | ---: |
| `5408c59f` | 129.884 | 133.982 | 138.979 | 133.982 |
| `f3512820` | 26.037 | 23.280 | 22.402 | 23.280 |

All 38 SHA-256 hashes of the complete RGBA frames matched across revisions.
The publisher selected bundle `1e56848f0afe483674b207546fedb4463adc0f53bab021f5bc484205dbdc69a9`.
The 42 output digests matched the previous bundle across all four tiers.

## Pixel reuse in the Full ring

Place all 38 packed frames on the original 1280 by 1280 canvas with the
published trim offsets. Compare each frame with the first. Of the 397,167
pixels with alpha in at least one frame, 166,812 change. The measurement
sets RGB to zero where alpha is zero.

A fixed 128-pixel grid shares byte-identical tiles across the frames for
27.44 MiB before packing and padding. Each frame uses 44–46 nonempty
tiles. This sample measures the storage and draw-count tradeoff. The
authoring source identifies the parts that change, including the glyphs,
corner lamps, aperture rim and pedestal.

## Rectangles with source samples at the cuts

The input was the published Full bundle `d3c8125b39df215ddc25e765429beb5e3b6e9e2ea0c31affa4e0a1e821c5c529`.
The probe restored the 38 frames from their packed pages. It split the
rectangles on a 64-pixel grid and charged each split for the added draws.
It stored one pixel of adjacent source on each side of a rectangle. The
probe packed distinct rectangles. It then restored their source bytes
because the packer fills RGB values at transparent edges.

| Draws per frame | Stored rectangles | Page dimensions | RGBA MiB |
| ---: | ---: | --- | ---: |
| 14 | 201 | 4088 × 3828 | 59.70 |
| 15 | 203 | 4088 × 3568 | 55.64 |
| 21 | 240 | 3776 × 3252 | 46.84 |
| 27 | 269 | 3512 × 3064 | 41.05 |

Each layout reproduced all covered pixels and alpha values at the source
size. Each stored rectangle also had the same source bytes in the one-pixel
margin used for bilinear samples at internal cuts. The 15-draw layout used
64% less texture payload than the Full sheet.

This test used offline packing. The runtime reads the inside rect of a
stored image. The publisher must keep the adjacent samples outside that
rect. Make the cuts after the quality converter supplies the complete
frame. The current part converter resizes each rectangle separately.

## Stable cuts across the four tiers

The probe used the 15-cut layout for all four tiers. It gave a part one
index across all tiers and reused identical stored rectangles within each
tier. It reproduced the alpha and covered RGB of all 152 frames and the full
RGBA samples at each internal cut. This probe used the sheet frames before
the game applied its sample inset.

| Tier | Unique rectangles | RGBA MiB |
| --- | ---: | ---: |
| Full | 203 | 55.696 |
| Half | 262 | 16.711 |
| Quarter | 263 | 4.472 |
| Potato | 273 | 0.410 |

## Full comparison through the renderer

The game samples two texels inside the baked frame. It stretches that
region to the trim size. The Full candidate clips its rectangles to that
region and applies the same stretch to the quads. It uses one 3968 × 3391
page, or 51.329 MiB. The source is bundle
`1e56848f0afe483674b207546fedb4463adc0f53bab021f5bc484205dbdc69a9`.

Build the local comparison library with `scripts/measure/eureka_gate_atlas_candidate.py`.
Give it the Full `triangle_gate_ring_spritesheet.ron` from that bundle and a
new output directory. Use the sprite renderer Python environment. Set
`AMBITION_CONTENT_LIBRARY` to the output `library.json` for both examples.

```sh
cargo run --locked -p ambition_render --example rigged_sprite_parity --features capture -- \
  --target triangle_gate_ring --centre-anchored --scale 0.225 --out /tmp/eureka-parity
cargo run --locked -p ambition_render --example rigged_sprite_bench -- \
  --target triangle_gate_ring --render --baked --actors 1 --actor-width 576 \
  --clip charge --frames 300 --warmup 120 --moving 1
```

Bevy drew all 38 frames at each of three widths on Vulkan llvmpipe. The
288-pixel width matches the gate in Eureka Court at one screen pixel per
world unit. The other widths were 433 and 1280 pixels. No channel differed
by more than 1 in the 8-bit readback. Rounding the stretch to four decimal
places increased this difference to 5 at 433 and 1280 pixels.

The moving test measured 300 frames per path after 120 warm-up frames.
The bench camera drew the 576-unit actor at 288 pixels. The values below
are the medians of three runs on the same adapter. The main pass includes
the full transparent pass for the view.

| Path | Texture ready (ms) | Frame median (ms) | Frame p95 (ms) | Main pass (ms) | Batches |
| --- | ---: | ---: | ---: | ---: | ---: |
| Baked | 386.0 | 6.96 | 9.27 | 0.657 | 1 |
| Direct parts | 197.6 | 7.13 | 9.78 | 0.572 | 1 |

One two-view run had two batches for each path. The frame medians were
18.52 ms baked and 17.63 ms direct. The gate frame exceeds the largest
impostor cell. Only the direct part path applies to this candidate.

## Live gate and quality changes

Run `scripts/measure/eureka_gate_atlas_candidate.py` with the same Full
sheet and `--live game/ambition_content_library` to make a game library
for the room test. The new library selects the part atlas at Full. All 18
quality-variant files have the same digests as the source selection.

```sh
AMBITION_EUREKA_TEST_LIBRARY=/tmp/eureka-live/library.json WGPU_BACKEND=vulkan \
  cargo test --locked -p ambition_app --test app_it \
  eureka_gate_keeps_drawable_pages_during_a_quality_change -- --ignored --nocapture
```

The test opens a connection to the orbital dock from Eureka Court. It
checks the charge frame against the simulation phase and holds the gate
halfway through opening. During an Ultra to Potato to Ultra switch, the
same ring and glyph entities draw from prepared pages. The test checks the
part slots against the current frame and the glyphs above the ring. It
waits for the old pages to retire, then resumes the simulation and checks
that the open gate returns to its idle row.

The installed app passed with both library selections on Vulkan llvmpipe.
The ring used 53,821,952 bytes at Ultra with the candidate and 161,435,320
bytes with the baked control. Both used 738,000 bytes at Potato. The stock
game selection still uses the baked ring. Hardware timing remains open.

## Ultra Hub and Cube

The game content at Ambition `0dd5540ab` includes the three Hall exhibits
and their foyer. The debug capture tool started in `central_hub_complex`.
It ran on Vulkan llvmpipe at 960 by 540. Both runs reached the screenshot
and reported zero images waiting for GPU preparation.

| View | Images in census | Image payload (MB) |
| --- | ---: | ---: |
| Gameplay | 385 | 475.7 |
| Cube on the Map page at tick 90 | 397 | 477.1 |

Set `AMBITION_PROFILE_CENSUS=1` and
`AMBITION_QUALITY_PROFILE=ultra`. Run
`capture_scene central_hub_complex player out.png 960x540 --warmup 330`.
Add `--open-menu map@90` for the second run. The camera census identifies
the active Cube camera. This command opens the menu but omits `--include-ui`,
so the Cube camera does not draw to the capture image. The image census
reports decoded texture payload. Use the 1440p test for the textures
allocated when the Cube camera draws.

The four Full triangle-ring pages used 161,435,320 bytes in both runs.
The ring is the largest image allocation by asset in these samples.

## Ultra Cube render textures at 1440p

Use the same Hub content and Vulkan llvmpipe. The test used a cached debug
executable with six pack and library manifests from `0dd5540ab`. The installed
art library supplied the PNGs. Use the same arguments for both captures and
add `--open-menu map@90` for the Map view.

```sh
AMBITION_PROFILE_CENSUS=1 AMBITION_QUALITY_PROFILE=ultra WGPU_BACKEND=vulkan \
  RUST_LOG=warn,wgpu_core::device::global=trace \
  capture_scene central_hub_complex player out.png 2560x1440 --warmup 330 --include-ui
```

Sum each live WGPU texture descriptor at the first shot request. Include
all mip levels, layers and samples. Match create and drop events by texture
ID and generation. Count render attachments by the descriptor usage flag.

| View | Live textures | Render attachments (MiB) | Other textures (MiB) | Total (MiB) |
| --- | ---: | ---: | ---: | ---: |
| Gameplay | 401 | 57.69 | 451.31 | 509.00 |
| Cube Map | 405 | 111.75 | 451.87 | 563.62 |

The Map added 54.63 MiB. Its 2560 × 1440 depth texture used 14.06 MiB.
Bevy 0.19.1 also created a 24 MiB point-light shadow cubemap, a 16 MiB
directional and spot shadow array, and a 1 KiB cluster texture. The Cube
uses unlit materials. Bevy allocates at least one shadow slot at the
configured size when a 3D view is active, even with zero shadow lights.
The other textures increased by 0.56 MiB. Both runs kept the four Full
gate-ring pages, which used 153.96 MiB.

The capture uses one raster sample. A 32-bit depth target at 1440p with
Ultra's four samples has 56.25 MiB of logical storage if allocated at that
size. The trace describes textures in the offscreen capture. To explain
the native reservation, measure the windowed game on hardware. Include
swapchain images, graphics buffers, and allocator pools in that test.

## Frame regions for exact texture copies

The same Full bundle `1e56848f` has eight idle frames and 30 charge
frames. A second packing trial used the first frame of each row as its
base. It found the pixels that change in any frame of that row. It grouped
adjacent changed pixels in rectangles and merged rectangles when the
added area was at most 128 texels. Both rows used 21 rectangles. The
current frame replaces a rectangle only when its bytes differ from
the base.

The trial stored 215 distinct crops, including the two bases. The packed
pages used 22,704,688 RGBA bytes. A 1280 by 1280 output costs 6,553,600
bytes for each independent frame in use. The total for the source pages
and one output was 29,258,288 bytes. The current baked sheet uses
161,435,320 bytes. The previously tested direct-part candidate uses
53,821,952 bytes and needs no output image for the direct path.

The probe rebuilt all 38 logical frames from the packed pages and
compared every RGBA byte. It restored source RGB at transparent pixels
before the copy. The worst case copies a base and 21 rectangles. The
idle and charge rows average 16.38 and 12.83 rectangle copies, respectively.
Measure copy and synchronization time, concurrent output count, and
readback at game scale before selecting this path. The existing prop
sample inset must still give the same result.
