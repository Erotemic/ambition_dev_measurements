# Cost of the axis walker with a registered controller path

The median paired CPU time ratio was 1.002. The middle 18 ratios
of the 64 pairs were between 0.987 and 1.014. Each pair gave the
same sum of the final x and y positions.

On 2027-01-01, two local builds of the movement core ran the same
room. The first used the code before G9 step 3. The second used the
code in the build of step 3 before the change to record travel on
a custom step. Both used optimization level 3 for the core.

Each run stepped 40 standard walkers on one flat floor for 3600
ticks at 60 Hz. They changed direction every 45 ticks and pressed
jump every 75 ticks. Each body had a different start phase.
Alternate the order of the two programs on the same CPU. Discard
the first two pairs. Measure user CPU time for each process.

This check covers the cost of motion in isolation. It excludes
the renderer, schedules and game systems. The standard profile tour
has no stage with this set of 40 bodies.
