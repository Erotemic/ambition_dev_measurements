# Small web demos, 2026-12-30

The full game used `320501657e`. Its package passed the file check. Seven
adaptive music descriptions were absent. The game stopped at startup.
The full transfer below ends at that failure. We made more media for the
demos after this run. Do not use the full transfer as a time or size for a
successful launch.

The browser builds used the demo changes through `3b6096a1de` on
`3794b11ca7`. The measurements precede the merge of the new suitcase
contents and the television interaction. The demos use the optimized served profile and a separate selection of files
for each game. Sizes are decimal MB. Code includes the WASM file and the
JavaScript files. The WASM data section includes static program data. It
is part of the code total. The assets column gives the raw size on the server.

| Build | Code | Gzip | Brotli | Files | Assets | Cold | Room (s) | WASM memory | JS heap | Warm (bytes) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Full | 736.72 | 123.01 | 83.73 | 82498 | 7252.47 | 83.75 | — | — | — | — |
| Hotel | 224.86 | 51.15 | 37.67 | 4526 | 273.63 | 55.17 | 17.2 | 853.93 | 47.40 | 24082 |
| Roo | 238.49 | 53.26 | 38.98 | 5341 | 287.60 | 69.74 | 19.8 | 1044.19 | 35.10 | 38978 |

Use `scripts/measure/measure_web.cjs` with `--launcher` for the demos.
Chromium 151 used SwiftShader and WebGL2 on this VM. The hardware selection
set Low. Each cold visit used a new profile on the local server with Brotli.
The same profile opened the game again for the warm visit. The time includes
the launcher and automatic Enter presses. The traffic includes the first
input and the wait after the room opened. WASM memory is the size of linear
memory at capture. It excludes the GPU and JavaScript heap. The numbers
are single observations. Other build or browser checks ran at the same time. Do not use them
as a frame rate or a hardware benchmark.

## What accounts for the size

- In the Hotel build at `57f1d47282`, the WASM file after wasm-bindgen
  was 224,729,133 bytes. With the same selection and `web_served_assets`
  in place of `visible_web_served,web_platform`, the file was 251,431,397.
  Gzip level 9 gave 51,125,963 and 53,030,127 bytes. Leaving the three other
  games out saved 1,904,164 bytes on the wire.
- The served Hotel table referred to 31.04 MB of binary part data and
  11.61 MB of body rigs. Four robot looks accounted for 11.46 MB of the
  rigs. Roo used 40.59 MB of binary part data and 12.67 MB of body rigs.
  These are input sizes before the linker combines equal data.
- The full effects bank was 16,791,400 bytes. The Hotel bank was 14,784,885
  bytes before compression. Most effects still have a shared owner.
