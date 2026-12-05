# Native meshes in portal windows

Ambition change `fe92c35095`. Portal Lab, Medium, llvmpipe, 960 by 600 pixels.

A test added a rigid box to the room at tick 55. The box was 28 by 36 by
24 world units. Its center was at (572, 724), and its depth was 2. It had
different colors on its faces. It did not intersect the exit plane at
X = 552.

The capture placed two reflected portals at tick 20. The entrance was at
(328, 737), faced left, and had a half length of 65. The exit was at
(552, 737), faced right, and had a half length of 46. The first observer
moved to (236, 735) at tick 60. A split-screen run added an observer at
(222, 674) at tick 58.

| Output at tick 110 | 3D portal color images | Color image bytes |
| --- | --- | ---: |
| Plane | 0 | 0 |
| Side-on | 1 at 256 by 600 texels | 614,400 |
| Oblique split-screen | 1 at 256 by 624 texels | 638,976 |

The side-on image shows the box both through the entrance and next to the
exit. The split-screen image shows the box next to the exit in both views.
Only the left view has an open window. The box also appears in that window.
The figures count RGBA8 color images. The render pass also uses depth and
temporary textures. This test records no GPU timings.
