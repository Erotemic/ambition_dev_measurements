# Asset Inspector publication preview

Superproject `28700e8f0` reads previews from selected sprite bundles while the
catalog build runs.

| Check | Time |
| --- | ---: |
| Read one replacement preview from a selection of 39,549 files and 2,030 sprite bundles | 0.157 s |
| Show a publication in an open Chromium tab while the catalog build waits | 1.01 s |
| Show its replacement in the same tab while the catalog build waits | 1.50 s |

The first check starts when the status reader reads the changed selection.
The Chromium check uses a small publication store. It starts each timer before
the publish call and stops it when the browser loads the image. The catalog
build waits for 30 seconds during this check.

The earlier 39,621-file catalog run took 90.1 seconds with Cargo and sprite
preview drawing off. That time includes catalog data and browser files.
