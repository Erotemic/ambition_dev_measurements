# Nested portal views, 2026-12-05

## Capture graph

The test uses two portals that face each other. The first camera and each
of its two nested cameras have different image targets. Each nested
window draws only in its parent capture. Each nested camera draws before
its parent camera. The target IDs stay the same on the next update.
With space for three captures, two are root captures and one is a child.
Zero nesting retires the nested targets.

A second test clips a mouth to a reflected parent polygon. It also checks
that a ray starts at the exit. An occluder behind the exit leaves the view
open. An occluder between the exit and the child mouth blocks the view.

The Medium preset and selected game features ran 103 portal tests and
630 renderer tests. Two renderer tests were ignored.

## Desktop image check

Portal Lab ran on llvmpipe at 960 × 600 with the Medium preset. The test
added a fixed magenta mesh and two reflected apertures that faced each
other. Their half-lengths were 70 and 49. The fixture used static windows
and increased the capture limit to 12. The two oblique runs used the same
scene and simulation tick. They changed only the nesting limit from zero
to two.

At tick 87, both oblique images showed the mesh directly and in its
first portal image. The run with nesting also showed it through the second
opening, at columns 129 through 180. The first portal image and direct mesh
kept the same columns in both runs. The control had 3,302 magenta pixels.
The nested run had 7,866. The plane output showed the repeated apertures.
The plane capture camera list contained no spatial cameras.

The capture used a temporary scene fixture and the game renderer in
`71215f9377`. It has no device timing data.

## Backdrop and pixel grid

An ECS test uses a 90-degree viewport, a reflected pair with a 0.9 scale,
and two target resolutions. The first nested backdrop used to take its
origin from the parent capture crop. In the first resolution, its anchor
was at (259.82, −5.15) in render units. The mapped viewport anchor was
at (368.8, 0).

The root and both nested views now carry the full observer viewport.
The test checks the mapped backdrop anchor and world extent at each
nested depth. It also checks one child texel per parent texel on both
axes. The portal and renderer suites passed 734 tests.

The assembled app passed the ARM64 Android check for the `android_dev`
feature set at API level 31. Rendering on a device remains open.
