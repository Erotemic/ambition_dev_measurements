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

This test used offline packing. Runtime sampling and frame time still need
measurements. The runtime already reads the inside rect of a stored image.
The publisher must keep the adjacent samples outside that rect. A quality
tier must resize the whole frame before it makes the cuts. The current
part converter resizes each rectangle separately.
