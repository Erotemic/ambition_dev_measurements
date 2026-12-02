# Part sprite distribution, 2026-12-02

Compose the Ambition asset tree with `scripts/package/package_asset_guard.py compose --strict-pack-assets` in release copy mode. Check `steamdeck`, `android` and `web`. The guard audits file membership and SHA-256 digests. Match the installed sprite files to the selected library's logical files. Read the Full clip tables and the four tiers of page references. Check part names and order against Full.

All three trees have the same hash manifest and each has 36,834 files. At each tier, all 650 part-only sheets have their part atlas pages and no baked sheet pages. Cosmic Mary-O has the atlas and the baked pages needed by its hybrid table. The burning shark still has a baked page for the platform reader. The distribution audit covers the release asset trees. Device render cost and GPU residency need hardware measurements.

The Warden and Mode Collapse keep their old frame dimensions, body metrics and actor sockets. The Full replay check found zero pixels outside tolerance across 50 frames per boss. The native boss loader bound seven part rows for each boss at all four tiers. The eight part atlas PNGs have the same digests before and after renderer `61fbb9ff`.

| Tier | Warden baked PNG bytes removed | Mode Collapse baked PNG bytes removed |
| --- | ---: | ---: |
| Full | 1,454,647 | 1,056,997 |
| Half | 557,912 | 425,031 |
| Quarter | 189,299 | 154,308 |
| Potato | 13,603 | 11,137 |
| Total | 2,215,461 | 1,647,473 |

The eight baked PNGs account for 3,862,934 bytes of the selected assets. The two Full baked pages had 4,520,000 texels, or 18,080,000 bytes at four bytes per texel.

Before selection `d88b482a9c6b15d9f020dae231821087cf7d75ccd09258460828682c9e9bd220`. After selection `0f951b8a1c4e47a720409846395d15180c87c24cd0f25b42b051924c003e4d2b`. Release hash-manifest SHA-256 `cb15175b0dbadf19b5f80090abb9150145860d61569377ea17c73dd8473276b3`.
