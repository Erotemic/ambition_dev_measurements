# Sprite parity coverage, 2026-12-02

Compare renderer `90c334b4` with `bbc27151`. Use
`parity_harness.py` to capture and compare four registered sheet
targets from an isolated copy of the tracked sources. The strict
run matches all 44 emitted files.

| Target | Captured files | Files omitted by the old harness |
| --- | ---: | --- |
| Mockingbird Boss | 9 | JSON sheet manifest and source credits |
| Pirate Admiral | 8 | 0 |
| Item icons | 22 | 0 |
| Goblin Cantina Chieftain | 5 | 0 |

The old strict run succeeds when the faction character has no baseline.
The new run fails for that request. It still reads a complete old-format
icon baseline. A failed recapture invalidates its target's old hashes.
Changing only Mockingbird's JSON row duration makes the strict run
fail with a text diff. A one-pixel change to an icon's alpha is
visible in the difference panel.
