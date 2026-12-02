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
