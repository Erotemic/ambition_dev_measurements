# Optimized edit builds and schedule startup

On 2027-01-02 at `2c1ab917e4` on `aivm-2404`, a combat edit took 2065.54 s on average.
With the call to `register_engine_rollback_state` removed, the mean fell to 1642.99 s.
**G = 422.55 s (20.46%).** The last library was `ambition_content` in both normal edits.
The jobs overlap. The difference measures the cost of registration across the build.

The launcher selected `CARGO_INCREMENTAL=0 cargo build -p ambition_app --bin ambition_game_bin --features profile --profile profiling --timings -j 4`.
All runs used the shared local target. Each pair changes the value of a private function
in `ambition_combat`. The omit run prepares the second pair. No program ran with registration
disabled. Both files are restored.

| Run | Wall s | Peak GiB | First-party unit s | Rollback share | Final binary s | Last five libraries and end time in s |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| cold | 3836.7 | 13.7 | 9927.2 | 15.6% | 5.5 | content 3830.9, p2d_rollback_ggrs 3782.6, app 3775.4, dev_ui 3717.9, input_opinions 3528.3 |
| combat1 | 2088.6 | 13.3 | 7801.6 | 19.6% | 7.9 | content 2080.4, app 2060.6, p2d_rollback_ggrs 2009.9, dev_ui 1878.9, demo_mary_o 1845.7 |
| combat2 | 2042.5 | 13.1 | 7922.4 | 19.7% | 6.5 | content 2035.8, p2d_rollback_ggrs 2026.8, app 1981.1, demo_mary_o 1944.6, dev_ui 1731.5 |
| omit | 645.5 | 10.8 | 2134.7 | 1.3% | 6.6 | content 638.7, app 634.1, dev_ui 514.9, demo_sanic 409.3, sim_harness 398.9 |
| limit1 | 1635.9 | 12.3 | 6126.2 | 1.0% | 5.8 | content 1629.9, app 1603.6, render 1547.9, demo_mary_o 1521.9, dev_ui 1400.0 |
| limit2 | 1650.1 | 10.5 | 5952.9 | 1.1% | 5.8 | app 1644.1, content 1639.8, demo_mary_o 1533.2, render 1438.3, dev_ui 1411.2 |

Peak is the sum of RSS in the Cargo session sampled every two seconds. Shared pages can count
more than once. Cargo reports the final binary unit, which includes the link and compilation of
the binary crate. The names omit `ambition_`. Here `p2d_` means `platformer2d_`.

The two schedule builds took 1044.0, 695.0, 705.4 ms in three launches. The time from process start to the end of that work was 47.91, 14.22, 13.94 s. The engine reported 47.56, 13.92 and 13.64 s before the first frame under Xvfb at Medium in Perspective. The timer uses Instant. The VM required TRACY_NO_INVARIANT_CHECK=1. No Tracy times are used. The build used the full registration and a temporary timer at PostStartup. It is separate from the six builds below.
