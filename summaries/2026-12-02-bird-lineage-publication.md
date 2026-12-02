# Black Swan, Haast's Eagle, and Dodo lineage audit

Read whole-character frames from the archived revisions with their own
generators. The audit records two visual eras each for Black Swan and
Haast's Eagle, and one for Dodo. Three intermediate Black Swan revisions
have the same pixels in the first and middle idle and walk frames.

The lineage census rose from 20 to 23 reviewed lineages, 51 to 56 reviewed
eras, and 261 to 269 milestones. All 269 milestones resolve in the history
store. All 76 maintained looks render with the archive and its cache absent.

## Target-owned runtime bytes

Build `black_swan`, `haast_eagle`, and `dodo` with
`scripts/regen/sprites.sh` in a separate library. Use
`design_history census --no-blame --json` with `AMBITION_ART_STORE` set
to that library's publication store. Generation
`20d987c629f9659ad1202002b533622f6a45d2e097d6fbdef66c2293c49d11da`
contains these three target bundles.

| Target | Full | Half | Quarter | Potato |
|---|---:|---:|---:|---:|
| Black Swan | 712,581 | 282,903 | 121,865 | 33,987 |
| Haast's Eagle | 476,192 | 163,011 | 70,460 | 24,946 |
| Dodo | 343,671 | 97,502 | 46,331 | 21,247 |

The counts exclude shared atlases and review files. The Full sheets
match all 192 frames from the source revision `46ae0839`. The three
bundle checks report complete quality conversion evidence.
