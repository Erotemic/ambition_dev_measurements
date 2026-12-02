# Mary-O paint viewport, 2026-12-02

Compare the Full publication before and after renderer `e50d0dbe`. Reconstruct each selected keyframe from its part table. Count a recovery when painted pixels extend above or below the original frame. Sum the areas of the part atlas pages.

| Target | Keyframes | Frames with recovered pixels | Full part atlas texels before and after |
| --- | ---: | ---: | ---: |
| `mary_o_v2` | 25 | 13 | 197,632 |
| `mary_o_v2_tall` | 470 | 91 | 307,200 |
| `mary_o_v2_tall_classic` | 248 | 87 | 223,232 |
| `mary_o_v2_fire` | 251 | 62 | 527,488 |
| Total | 994 | 253 | 1,255,552 |

The published frame changed from 160 × 192 to 160 × 224. Crop the reconstruction to the original frame to compare its pixels. Only `mary_o_v2_fire` `transform[3]` changed in that area. The fire effect regained pixels at the edges of its old drawing layer. `measure_published_flipbooks.py` compared all 994 frames with a separate paint pass and found zero failures. This comparison counts texture texels. It contains no GPU residency or timing measurements.

The previous selection was `915015431ef59cc38e8349445b3790b91d82c0076da91b9d617c71e87057144e`. The updated selection was `d88b482a9c6b15d9f020dae231821087cf7d75ccd09258460828682c9e9bd220`.
