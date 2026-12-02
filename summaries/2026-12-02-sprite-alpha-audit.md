# Sprite alpha audit, 2026-12-02

Compare renderer `aaedb34f` with `90c334b4`. The raw-call check reads
Python draw calls in `core`, `authoring`, and `targets`. The remaining
raw calls mark source layers, masks, native ink modes, or review images.
The check has no file exemptions. The 28 focused tests pass.

The Card Shark projectile puts a white glint over an opaque card. The
old glint set the painted pixels to partial opacity. The glint now
blends over the card. Across the eight travel frames, 327 pixels
change and 56 become fully opaque. The largest increase in alpha is
49 of 255. The actor sidecar, sheet RON and sheet YAML match byte for
byte. The authored positions, phase and outline geometry are the same.

Strict parity finds 43 identical files for Box Jellyfish, Fia Void,
both Bandits, the breakable crate and the mine seam. The seven
automaton explosion files and the four live and spent bonus block
rasters also match. Fia Void and the mine seam report the same
frame-edge warnings in both renders.

Run `./scripts/regen/sprites.sh --target card_shark_playing_card` and
`./scripts/regen/quality_variants.sh --sprites-only --target
card_shark_playing_card`. Generation `4cdf4c76` selects the new
card. The quality verifier reports zero defects and complete
conversion evidence.
