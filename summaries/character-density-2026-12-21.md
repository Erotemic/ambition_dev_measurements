# Character texture density, 2026-12-21

Renderer `ea0a912d` measured the selected publication with
`./scripts/regen/sprites.sh --density-report /tmp/character-density.csv`.
The seven catalogs used 954 different sheets. This is a sample of
published assets during a rollout. It does not predict a clean build.

| Full tier result | Parts | Baked |
| --- | ---: | ---: |
| Below normal tolerance | 409 | 107 |
| Within normal tolerance but below close tolerance | 399 | 11 |
| Within close tolerance | 12 | 3 |
| Above close tolerance | 7 | 0 |

Six other sheets depend on placement. All six pilot sheets met the
close budget within 2% at Medium. The Patent Clerk went from about
one third of the target to 100%. The full sheet metadata stayed
identical. The same Medium attack frame showed sharper hair, face
and fingers. The camera showed 315 world units across the view.

Page costs can move in either direction. At Medium, the Golden Eagle
went from 64,320 to 25,728 page texels. Willson went from 91,154 to
713,216. These counts include packing space. They exclude metadata,
mipmaps and other GPU costs. Compare memory after each group.
The other pilot sheets were the platypus, wild frog and Haast's eagle.
The old Haast's eagle bundle also lacked the current windup row and
attack timing. Exclude it from comparisons that require identical clips.
