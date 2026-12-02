# GNU-ton visual lineage, 2026-12-02

Compare the first rest frame of the named historic sheet and the full
canonical stills of the scholar rig. Archived views use the exact sheet
and row for each milestone with a frame pick. The audit keeps 17 milestones
in 10 visual eras.

| Lineage | Milestones | Visual eras |
| --- | ---: | ---: |
| Mounted GNU-ton | 5 | 3 |
| Giant gnu | 5 | 2 |
| Standalone scholar | 3 | 3 |
| SVG scholar fighter, villain, and boss | 4 | 2 |

The giant's rest frames at `50631774822a` and `a18c28260dbd` have the same
768 by 576 RGBA pixels. `a6e2ab1d2342` changes the full silhouette and
adds upward horns, a shaggy back, and shoulder trim. The rigged scholar's
round face and tied wig at `d3778757c3ec` share one era with the earlier
low book and quill pose. `ba9ce46bf70f` changes the face, brow, and wig.
The lower guard and nose at `b697f6398511` keep that look.

The maintained round face uses the face, wig, and expression layers from
`d3778757c3ec`. The current fighter rig supplies the body and pose. Run
`./scripts/regen/lineages.sh gnu_ton_scholar_rig` with both archive paths
set to absent paths. This renders the round face and the three current
scholar previews from current sources.

The full maintained render resolved all 73 looks with
`AMBITION_HISTORY_STORE` and `AMBITION_DESIGN_HISTORY_CACHE` set to absent
paths. The three original scholar preview files matched their baseline
hashes. The Asset Inspector attached the round face to the fighter sheet
as a maintained preview and attached the historical stills to both eras.

The selected census moved from 12 reviewed lineages and 35 reviewed eras
to 16 and 45. The 17 GNU-ton review milestones resolved in the history
store. The commit attribution for each previously recorded milestone
matched the baseline.

## Selected fighter bundle

The normal publisher rebuilt the fighter from renderer commit `3c6ceee0`.
It selected bundle `2181b4cd` in library generation `ba60c205`. Twenty
of the 21 members matched bundle `48fcf14b` byte for byte. The actor
sidecar uses the current `art_label` field in place of `display_name`
with the same value. The field change reduces the Full tier by three
bytes. The bundle passes the quality check with conversion evidence.
