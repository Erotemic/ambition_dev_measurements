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

## First image after a resize

Ambition `d1b6782d8c`. Same Portal Lab scene, Medium, llvmpipe. The
target changed from 128 by 649 to 256 by 649 texels at tick 71. The
window showed the box in all five frames from tick 70 to tick 74.
The count of magenta pixels inside the entrance stayed at 504.

A control skipped the 3D draw at tick 71. The plane image filled the
window on that tick, and the box returned at tick 72. The plane-only
captures at tick 73 matched across all RGB pixels before and after
the change.

## Exit-plane clipping

Ambition `e5f910384f`. Same Portal Lab scene, Medium, llvmpipe, tick 73.
The box from the first test stayed in the scene. Two fixed meshes were
placed at the exit at X = 552. A magenta box spanned X = 546 to 550 at
depth -23. A yellow box spanned X = 546 to 558 at depth -22.

| Capture | Magenta pixels in the window | Yellow pixels in the window | Clipped draws |
| --- | ---: | ---: | ---: |
| Control with the clip disabled | 242 | 894 | 0 |
| Exit-plane clip | 0 | 741 | 4 |
| Exit-plane clip, split-screen | 0 | 737 | 4 |

The direct view shows both fixed meshes in the control and with clipping
enabled. In the capture, the magenta mesh is outside the exit half-plane.
The yellow mesh keeps its visible part. The direct-view comparison used
the same pixels around the exit in both frames.
