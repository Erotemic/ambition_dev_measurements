# Oblique portal views in Portal Lab

Ambition `1e2d12d698`. Medium, llvmpipe, 960 by 600 pixels. The scene
used the apertures and observers in the [native window capture
record](spatial-portal-windows-20261205.md). The box in this test had no
rotation. Its top was green and its underside was magenta.

At tick 73, the camera used these vectors from the scene toward the view.
The face column refers to the box seen through the entrance.

| View | Capture direction (X, Y, Z) | Color target | Box face |
| --- | --- | --- | --- |
| Oblique reflection | (0.3052, -0.1564, 0.9393) | 256 by 649 | Underside |
| Oblique rotation | (0.3052, 0.1564, 0.9393) | 256 by 649 | Top |
| Side-on reflection | (0, 0, 1) | 256 by 600 | Front |
| Oblique reflection, split | (0.3052, -0.1564, 0.9393) | 256 by 624 | Underside |
| Oblique reflection, cards only | (0.3052, -0.1564, 0.9393) | 256 by 649 | No box in this scene |

The direct oblique view shows the top of the box for both portal
conventions. In split-screen, only the first observer had an open window.
The reflection changed the target from 128 by 649 to 256 by 649 texels at
tick 71. The window used its 2D picture for that frame and showed the box
again at tick 72. This test records no GPU timings.
