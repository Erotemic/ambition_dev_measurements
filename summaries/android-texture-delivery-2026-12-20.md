# Android texture delivery, 2026-12-20

The debug-signed x86_64 APK set decreased from approximately 5,329 MiB
to 3,181 MiB (40%) at `6d4c20c81f`. Both builds used the same cached native
library and the same content publication. The totals include the base APK
and the asset APKs. They exclude audit files and installed storage.

The asset contract decreased from 70,719 to 68,482 files. The difference
was 2,237 full-resolution PNGs. The largest savings came from part pages
(969 MiB), parallax layers (703 MiB), and sheet pages (475 MiB). The three
remaining asset APKs passed the byte audit. Ogg files occupied 1,059 MiB.

This measurement isolates packaging. It does not measure ARM64 code size
or game performance.
