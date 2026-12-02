# Supersampled prop alpha, 2026-12-02

Compare renderer `4cdf53f9` with `aaedb34f`. Render the `entities` and
`sanic_support_entities` targets at their normal four-times supersample
scale. Compare image files and review changed props over a checkerboard.

| Full-resolution tile | Alpha range before | Alpha range after |
| --- | --- | --- |
| Hard blink wall tile | 171–255 | 255 |
| Solid tile | 202–255 | 255 |

Translucent highlights now tint the opaque base. The blueprint door,
soft blink tiles, and switches keep the same dimensions. The edge exit
pane, fire glow, soft glow, and water ripples use authored alpha
values. Their four image files match byte for byte. The blind trial of
blending every draw changed all four. In the soft glow, 11,892 of
16,384 pixels gained opacity.

Of 59 generated files, 38 match byte for byte. Eighteen runtime textures,
two contact sheets, and the entity authoring manifest changed. The 17
core frame and alpha blending tests pass. They check the composed ink and
the explicit source-alpha path through the supersampled renderer.

Run `./scripts/regen/sprites.sh --target entities sanic_support_entities`
and `./scripts/regen/quality_variants.sh --sprites-only --target entities
--target sanic_support_entities`. The quality verifier reports zero
defects and complete conversion evidence for both targets. All 225
runtime members in the trial library match the corresponding selected
files in generation `0cb0de1e`, including the reduced tiers.

Capture `biome_blueprint` at 960 by 540 pixels and tick 60 with
`AMBITION_QUALITY_PROFILE=medium`, the Plane renderer, and Vulkan
llvmpipe. The two library selections differ by the two prop bundles.
Use the committed room themes with the capture binary. Both runs
have identical body and view records. The door panel shows the new
ink over its fill. The scene's themed hard blink panel matches in
both captures. The alpha range above is for the generic hard blink
tile.
