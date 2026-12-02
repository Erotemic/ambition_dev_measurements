# Train Robber and Green Iguana visual lineage, 2026-12-02

Compare the full rest frames from the original renderer revisions. Render
the source frame and recover the selected frame from the historical sheet.

| Character | Revision | Frame | Result |
| --- | --- | --- | --- |
| Folding robot | `a773d878`, `7ce713ae`, `9cb0babc` | `robot_idle`, then `idle` | The three source frames have the same 301 by 478 visible RGBA pixels. |
| Standalone robot | `444a51ea` | `idle` | The wider stance, round red shoulder plates, and low rail shoes form a distinct era. Six visible RGBA pixels differ between the old and maintained source frames. |
| Green Iguana | `cf9edfac`, `329a6622` | `idle` | The first forest iguana and the shared paint and gait refactor have identical 192 by 96 RGBA frames. |

The part sheet at `9cb0babc` recovers the same folding robot silhouette
as the study at `7ce713ae`. The recovered stills differ at 193 pixels
near the chest. The largest difference is eight 8-bit channel values.
All five new frame picks resolve. The first folding study already has a
record for its locomotive frame. The folding robot uses the frame from
the next study, which has identical source pixels.

| Selected census | Before | After |
| --- | ---: | ---: |
| Lineages | 233 | 234 |
| Visual eras | 221 | 224 |
| Milestones | 248 | 253 |
| Reviewed lineages | 16 | 17 |
| Reviewed eras | 45 | 48 |
| Character targets with a lineage | 268 | 269 |

All 253 milestones resolve in the history store. The attribution for
each of the 248 earlier records is unchanged. Run
`./scripts/regen/lineages.sh train_robber --json` with
`AMBITION_HISTORY_STORE` and `AMBITION_DESIGN_HISTORY_CACHE` set to absent
paths. All four maintained preview files have the same hashes before and
after the audit. The runtime forms and animation data are unchanged.
