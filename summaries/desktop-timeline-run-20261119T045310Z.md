# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `ea02b9a4e5b3` on `main` |
| working tree | DIRTY — the binary is not this commit alone |
| cargo profile | `profiling` (`target/profiling`) |
| cargo features | `<none>` |
| executable | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin` |
| capture target | `direct-built-binary` |
| package / bin | `ambition_app` / `ambition_game_bin` |
| rust target | `x86_64-unknown-linux-gnu` |
| rustc | `rustc 1.98.0 (88d9e12ae 2026-08-18)` |
| capture mode | `timeline-run` |
| run command | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin ` |
| host | `calculex` |
| kernel | `Linux calculex 5.15.0-202-generic #212-Ubuntu SMP Thu Oct 15 16:49:38 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux` |
| workload census | on at 1 Hz |
| headless | no |
| scenario | `ambition-autoplay` |

**Tracy-first paired capture.** The primary frame, census, and native
`perf` reports come from a separate build **without Tracy**. The
`tracy_diagnostic/` directory is the first launch built with the `profile`
feature for per-system zone analysis. Do not combine their absolute
frame-time or CPU percentages as if they were the same run.
No native recorder remains active during Tracy shutdown/export.
If the primary pass lacks GPU/render diagnostics, inspect the Tracy
pass at `tracy_diagnostic/render_diagnostics.csv`.

- Tracy diagnostic build/launch status: `137`.

Release-level optimization with symbols and line tables kept, so this
is representative of shipped runtime performance and still attributable.

- model name	: Intel(R) Core(TM) i7-7700HQ CPU @ 2.80GHz
- logical_cpus=8
- MemTotal:       32393480 kB

## Frame pacing

| observed frame cap | observed present mode |
| --- | --- |
| `Off` | `Immediate` |

VSync and frame cap were off in all sampled rows.

## Renderer

```text
AdapterInfo { name: "Intel(R) HD Graphics 630 (KBL GT2)", vendor: 32902, device: 22811, device_type: IntegratedGpu, device_pci_bus_id: "0000:00:02.0", driver: "Intel open-source Mesa driver", driver_info: "Mesa 23.2.1-1ubuntu3.1~22.04.4", backend: Vulkan, subgroup_min_size: 8, subgroup_max_size: 32, transient_saves_memory: false }
```

Hardware rendering was available and used.

## Session

Observed span of the game's own log: **100.8s**.

## Frame time

81 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     20.4      68    19.7    10.8    37.7    60.7    496.1
     19.1      50    25.3    16.4    18.1   468.8    468.8
     36.0       4   244.6   233.4   317.1   317.1    317.1
     35.0       4   269.0   292.2   303.4   303.4    303.4
     38.3       6   204.9   195.7   289.5   289.5    289.5
     62.9       5   199.6   214.3   283.8   283.8    283.8
     34.0       6   191.3   194.2   240.7   240.7    240.7
     61.7       5   211.9   214.5   228.0   228.0    228.0
```

Full series: `frame_times.csv`.

60 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   29.832s     496.2 ms
   28.519s     468.8 ms
   34.256s     226.4 ms
   34.593s     221.6 ms
   34.888s     209.1 ms
   16.120s     194.2 ms
   35.164s     188.9 ms
   35.717s     184.4 ms
   35.442s     183.0 ms
   35.992s     169.4 ms
```

Full list: `frame_spikes.csv`.

## Room reveal

Placeholder rectangles drawn (an actor resolved no sprite), counted over the whole run. The hall reveal fired one hundred and eleven of these on 2026-09-01 and they were the campaign's main evidence:

```text
  never materialized      0   nothing decoded its sheet
  retired                 0   decoded, then dropped by a quality change — a re-realization owed, not art nobody asked for
  undeclared              0   no loaded content declares the name (typo, or art not published)
  total                   0
```

Room transitions, and how long the cover held for art:

```text
  seq  wait_ms  covered  move
    1       18     True  central_hub_complex -> hall_of_characters
    2      195     True  hall_of_characters -> central_hub_complex
    3      123     True  central_hub_complex -> primeval_trailhead
    4       46     True  primeval_trailhead -> primeval_treetops
    5       45     True  primeval_treetops -> primeval_canopy
    6       18     True  primeval_canopy -> primeval_tyrant_hall
```

Frames over 33.4 ms AFTER the last transition was logged (t=92.585s): **0**.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

⛔ **THE SPIKE LOG HIT ITS 60-LINE CAP, so this count is a FLOOR, not a total.** Percentile summaries continued; the per-frame lines did not.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 1244 images / 464.3 MP in total; 100 were notable enough to print.

```text
ordered by: frame
before central_hub_complex: 5 image(s), 24.4 MP
  unknown                  2    17.7 MP
  vanity-card              1     3.0 MP
  boss-sheet               1     2.5 MP
  fx-sheet                 1     1.2 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      5.7        4       3      1       0      1
      9.8        4       3      1       0      1
     13.8        4       3      1       0      1
     17.8        4       3      1       0      1
     22.5        6       4      1       1      1
     26.6       11       9      1       6      1
     30.7       11       7      1       4      1
     35.0       11       7      1       4      1
     39.4       11       7      1       4      1
     43.7       11       7      1       4      1
     47.8       11       7      1       4      1
     52.0       11       7      1       4      1
     56.3       11       7      1       4      1
     60.7       11       7      1       4      1
     64.9        8       6      1       3      1
     69.0        7       5      1       2      1
     73.0        7       3      1       0      1
     77.0        7       5      1       2      1
     81.0        7       3      1       0      1
     85.1        7       5      1       2      1
     89.1        7       3      1       0      1
```

Peak world-rendering cameras: **1** at t=5.7s.

The world was drawn **once** per frame throughout: one active
world-rendering camera, no portal capture and no second view. Repeated
world rendering is not what this run's frame cost is.

Distinct cameras seen, by role:

```text
             hud  Front HUD Camera
      local_view  Main Camera
       offscreen  rigged impostor camera, rigged impostor unpremultiply camera, room front field camera
           other  Cube pause camera, Cube scrim display camera, Developer Panel Camera
```

Per-sample rows: `camera_views.csv`.

## Portal and offscreen workload

Peak active portal capture rigs: **0** of 0 at t=5.7s.

```text
        t  rigs  active  budget
      5.7     0       0  captures<=2
     11.8     0       0  captures<=2
     17.8     0       0  captures<=2
     24.5     0       0  captures<=2
     30.7     0       0  captures<=2
     37.1     0       0  captures<=2
     43.7     0       0  captures<=2
     49.9     0       0  captures<=2
     56.3     0       0  captures<=2
     62.9     0       0  captures<=2
     69.0     0       0  captures<=2
     75.0     0       0  captures<=2
     81.0     0       0  captures<=2
     87.1     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **6** (largest dimension 576px) at t=25.6s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       2048        1748        0        0
       end      32768        2724        2        1
      peak      32768        2724      538        1
```

Entity count rose by 30720 and then held flat at 32768 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **16461** (379 visible), text2d 105, per-view projections 26 at t=49.9s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **4166** in 37 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         1.378          2.993       80  render/msaa_writeback/elapsed_gpu
         0.828          3.334       81  render/ui/elapsed_gpu
         0.547          0.771       80  render/upscaling/elapsed_gpu
         0.429          0.739       67  render/main_opaque_pass_2d/elapsed_gpu
         0.020          0.068       81  render/ui/elapsed_cpu
         0.013          0.046       67  render/main_opaque_pass_2d/elapsed_cpu
         0.005          0.021       80  render/msaa_writeback/elapsed_cpu
         0.004          0.018       80  render/upscaling/elapsed_cpu
         0.002          0.003       81  render/main_transparent_pass_2d/elapsed_gpu
         0.001          0.004       81  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
    888985.185    4782192.000       81  render/ui/fragment_shader_invocations
    230069.493     332928.000       67  render/main_opaque_pass_2d/fragment_shader_invocations
       658.173        994.000       81  render/ui/vertex_shader_invocations
       328.099        496.000       81  render/ui/clipper_primitives_out
       328.099        496.000       81  render/ui/clipper_invocations
         4.000          4.000       67  render/main_opaque_pass_2d/vertex_shader_invocations
         2.000          2.000       67  render/main_opaque_pass_2d/clipper_invocations
         2.000          2.000       67  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000       81  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000       81  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000       81  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000       81  render/main_transparent_pass_2d/clipper_primitives_out
```

- CPU pass timings: **measured** (5 spans).
- GPU pass timings: **measured** (5 spans).
- Pipeline statistics: **measured** (12 diagnostics).

Full series: `render_diagnostics.csv`.

## Bevy systems and zones (Tracy)


`perf` cannot produce this: a Bevy system is not a native symbol, and a
render pass is a graph node rather than a function. Counts matter as much
as totals -- a cheap zone entered ten thousand times is a scheduling
problem, not a slow function.

## Whole session, ranked by total time

```text
  total_ms     count   mean_us    max_us  worst  zone
   90376.8         1 90376798.7 90376798.7   100%  bevy_app
   90282.2         1 90282184.4 90282184.4   100%  render thread
   87538.8      1021   85738.3 2916878.2     3%  update
   84853.8      1021   83108.5 2849693.2     3%  main app
   84845.7      1021   83100.6 2849681.5     3%  schedule{name=Main}
   58113.0      1021   56917.7 1530646.0     3%  schedule{name=PreUpdate}
   55519.2      1021   54377.3 1491898.0     3%  system{name="bevy_ggrs::schedule_systems::run_ggrs_schedules<bevy_ggrs::GgrsConfig<ambitio
   55160.7      2468   22350.4  823128.3     1%  ggrs{name="HandleRequests"}
   55127.2      2468   22336.8  823116.1     1%  schedule{name="AdvanceWorld"}
   55094.2      2468   22323.4  823098.8     1%  schedule{name=AdvanceWorld}
   54943.0      2468   22262.2  823010.2     1%  system{name="<bevy_ggrs::GgrsPlugin<bevy_ggrs::GgrsConfig<ambition_platformer2d_rollback_g
   54918.9      2468   22252.4  822994.2     1%  schedule{name=GgrsSchedule}
   16351.9      2468    6625.6   21410.3     0%  system{name="ambition_platformer2d_actor_monolith::body::actors::update::integrate_sim_bod
   13799.0      1021   13515.2 1553014.3    11%  schedule{name=Update}
   10732.8      1021   10512.0  326491.8     3%  sub app{name=RenderApp}
   10712.6      1021   10492.3  326482.4     3%  schedule{name=RenderRecovery}
   10594.9      1021   10377.0  326321.2     3%  system{name="bevy_render::run_render_schedule"}
   10550.3      1021   10333.3  326258.9     3%  schedule{name=Render}
    5560.9         1 5560898.7 5560898.7   100%  plugin build{plugin="ambition_app::app::plugins::AmbitionGameSimulationPlugin"}
    5504.8         2 2752381.8 5504759.4   100%  asset loading{loader="bevy_kira_audio::source::ogg_loader::OggLoader" asset="audio/music/g
    4971.3      1021    4869.1  305138.7     6%  schedule{name=PostUpdate}
    4854.1      1021    4754.3 2810993.5    58%  schedule{name=Last}
    4103.9      1021    4019.4  109063.5     3%  system{name="bevy_render::renderer::render_system"}
    4098.9      1021    4014.6  109059.0     3%  main_render_schedule
    3843.7      1021    3764.7  107614.2     3%  schedule{name=RenderGraph}
    2915.5         1 2915509.3 2915509.3   100%  plugin build{plugin="ambition_content::provider::AmbitionExperiencePlugin"}
    2855.6      2468    1157.1    3262.7     0%  system{name="ambition_combat::targeting::select_actor_targets"}
    2671.2      1021    2616.3  251056.8     9%  sub app{name=RenderExtractApp}
    2359.6      2468     956.1    2905.9     0%  system{name="ambition_platformer2d_actor_monolith::body::perception::collect_perception_pe
    2200.5    516313       4.3   25759.8     1%  multithreaded executor
    2185.5      1021    2140.5   28519.5     1%  system{name="bevy_core_pipeline::schedule::camera_driver"}
    2151.0         1 2150999.1 2150999.1   100%  plugin cleanup
    2148.2         1 2148179.1 2148179.1   100%  plugin cleanup{plugin="bevy_rich_text3d::Text3dPlugin"}
    2074.3      3898     532.2   25532.5     1%  schedule{name=Core2d}
    2021.7      1021    1980.1   88748.5     4%  schedule{name=ExtractSchedule}
    1914.0         1 1913994.0 1913994.0   100%  plugin build{plugin="ambition_content::plugin::AmbitionContentPlugin"}
    1853.6      2468     751.1    2380.7     0%  system{name="ambition_platformer2d_actor_monolith::body::actors::update::tick_actor_brains
    1529.2      2468     619.6    4063.3     0%  system{name="ambition_combat::extension::contact::facts::queue_body_contacts"}
    1478.0         1 1478007.5 1478007.5   100%  plugin build{plugin="ambition_content::bosses::AmbitionBossContentPlugin"}
    1475.6         1 1475552.3 1475552.3   100%  plugin build{plugin="ambition_content::bosses::specials::BossSpecialContentPlugin"}
```

`worst` is the share of the zone's whole-session total spent in its single
slowest call. A zone at 90% is not a per-frame cost at all -- it is one
hitch that a total cannot distinguish from steady work. Rank those with the
steady-state table below, and find WHEN they hit in `frame_spikes.csv`.

## Steady state, ranked by recurring cost

The same zones with each one's SLOWEST call removed, so a one-time
compile/load/build cannot outrank work that recurs. `per_call_us` is what
the zone costs on an ordinary frame; multiply it by the frame count to see
what removing it would actually buy.

```text
 steady_ms  per_call_us     count    min_us  zone
   84621.9      82962.7      1021   12055.1  update
   82004.1      80396.2      1021   10161.4  main app
   81996.0      80388.3      1021   10155.6  schedule{name=Main}
   56582.4      55472.9      1021    1082.0  schedule{name=PreUpdate}

Full report: `tracy_summary.md`. Raw `tracy.trace`: local capture directory only.

## Which phase of the frame owned the time

Mean milliseconds per frame over 3102 frames, summing to 27.20ms:

```text
   15.19 ms   55.8%  PreUpdate
    5.47 ms   20.1%  outside
    3.31 ms   12.2%  Update
    1.91 ms    7.0%  PostUpdate
    0.57 ms    2.1%  Last
    0.44 ms    1.6%  RunFixedMainLoop
    0.22 ms    0.8%  First
    0.06 ms    0.2%  SpawnScene
    0.04 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
   15.19    33.83     2.23   PreUpdate
    5.47    10.28     1.88   outside
    3.31     6.67     2.02   Update
    1.91     4.85     2.55   PostUpdate
    0.57     1.09     1.92   Last
    0.44     0.82     1.85   RunFixedMainLoop
    0.22     0.52     2.38   First
    0.06     0.10     1.77   SpawnScene
    0.04     0.09     1.99   StateTransition
```

⛔⛔ **THIS SPLIT IS NOT CPU WORK.** The game emitted `untrustworthy=render_blocking` for this run: the census attributes wall time between markers, so time spent BLOCKED on the GPU lands in whichever phase brackets it. A phase at 30% here may be waiting, not working, and nothing in the numbers distinguishes the two.

Use it for the frame TOTAL and for comparing one run against another taken the same way. To attribute CPU cost to a phase, take a run with no rendering — or get per-system zones, which need Tracy to actually connect.
```text
```

From `[census] phases`, which needs no profiler and works on every
platform that can write to stderr. `outside` is the gap between the end
of `Last` and the next `First`: present/vsync wait when windowed, the
runner loop when headless. A phase with no mark of its own is charged to
the phase before it, so these are frame shares rather than schedule
totals. Full series: `schedule_phases.csv`.

## Observer effect (what the profiler itself cost)

```text
  99.3%  the game itself
   0.7%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 99.3%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  90.5%  game binary + its Rust/C deps
   8.2%  kernel
   1.1%  GPU driver / graphics stack
   0.2%  audio
```

From `perf-report-by-dso.txt`, SELF time (`--no-children`), so the rows
partition the capture. If the top bucket is not the game binary, ranking
game symbols is ranking the wrong machine layer.

If present, active-match native reports exclude startup and results
screen time; see `match-window.json` for the selected interval.

This split is by SHARED OBJECT, not by thread: statically linked
profiler, allocator, and runtime code all report as the game binary.
Read it together with the observer-effect section above.

Top native symbols:

```text
     3.91%  Async Compute T  ambition_game_bin                [.] <ambition_platformer2d_core::layered::Grid>::near
     1.99%  Async Compute T  ambition_game_bin                [.] ambition_platformer2d_core::ledge_grab::runtime::probe_ledge_grab_in_frame
     1.67%  ambition_game_b  libc.so.6                        [.] __memcmp_avx2_movbe
     1.43%  ambition_game_b  ambition_game_bin                [.] ambition_combat::targeting::select_actor_targets
     1.38%  Async Compute T  libc.so.6                        [.] __memmove_avx_unaligned_erms
     1.37%  Async Compute T  ambition_game_bin                [.] <ambition_platformer2d_core::frame::material_cast::MaterialCastCells>::polygon_axis_contact
     1.33%  ambition_game_b  libc.so.6                        [.] __memmove_avx_unaligned_erms
     1.29%  Async Compute T  ambition_game_bin                [.] <ambition_platformer2d_core::frame::material_cast::MaterialCast>::cells
     1.23%  ambition_game_b  ambition_game_bin                [.] _mi_page_malloc_zero
     1.14%  Async Compute T  ambition_game_bin                [.] ambition_platformer2d_core::frame::material_cast::closest_polygons
     1.07%  Async Compute T  ambition_game_bin                [.] ambition_platformer2d_core::movement::update_body_with_frame_clusters
     0.98%  Async Compute T  ambition_game_bin                [.] <ambition_platformer2d_core::frame::material_cast::cell::MaterialCell>::bounds
     0.97%  Async Compute T  ambition_game_bin                [.] ambition_platformer2d_core::frame::thread::validate_volume_bounds
     0.90%  IO Task Pool (1  ambition_game_bin                [.] <fdeflate::decompress::Decompressor>::read
     0.87%  ambition_game_b  ambition_game_bin                [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run
     0.83%  Compute Task Po  [kernel.kallsyms]                [k] syscall_return_via_sysret
     0.78%  Async Compute T  ambition_game_bin                [.] _mi_page_malloc_zero
     0.78%  ambition_game_b  ambition_game_bin                [.] <ambition_platformer2d_core::layered::Grid>::near
     0.76%  ambition_game_b  ambition_game_bin                [.] <ambition_platformer2d_core::frame::material_cast::MaterialCastCells>::polygon_axis_contact
     0.71%  Async Compute T  ambition_game_bin                [.] floorf
     0.71%  Async Compute T  ambition_game_bin                [.] <ambition_platformer2d_core::frame::similarity::Sim2>::from_wide_translation
     0.69%  IO Task Pool (0  ambition_game_bin                [.] <fdeflate::decompress::Decompressor>::read
     0.69%  ambition_game_b  ambition_game_bin                [.] <ambition_platformer2d_core::world::SurfaceChain as ambition_platformer2d_core::layered::Spatial>::swept_bounds
     0.66%  ambition_game_b  [unknown]                        [.] 0000000000000000
     0.65%  Async Compute T  ambition_game_bin                [.] mi_free
     0.65%  Async Compute T  ambition_game_bin                [.] ambition_platformer2d_core::frame::material_cast::primitive_cast
     0.62%  ambition_game_b  ambition_game_bin                [.] <ambition_entity_catalog::MoveSpec>::strike_reach
     0.60%  ambition_game_b  ambition_game_bin                [.] mi_free
     0.57%  Async Compute T  ambition_game_bin                [.] <ambition_platformer2d_core::frame::similarity::Sim2>::admits_resolution
     0.56%  Async Compute T  ambition_game_bin                [.] ambition_platformer2d_core::movement::collision::material_axis_hits
     0.56%  Compute Task Po  [unknown]                        [.] 0000000000000000
     0.52%  Compute Task Po  ambition_game_bin                [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor
     0.49%  Async Compute T  ambition_game_bin                [.] ambition_platformer2d_core::movement::collision::sweep_player_axis_clusters
     0.44%  Async Compute T  ambition_game_bin                [.] <ambition_platformer2d_core::frame::material_cast::cell::MaterialCell>::at
     0.44%  ambition_game_b  ambition_game_bin                [.] blake3_hash_many_avx2
```

## Assets and render resources

- Decoded images: 111 → 1248 (464.7 MP, 1858.7 MB of decode work).
- Images resident at end: 304.
- **Resident image BYTES at end: 1857.4 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 30 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **534 images (223.7 MP)** at 21.5s. Each is extracted into the render world once, so this is what a frame spike is made of.

⚠ FIRST ROOM: 16 notable decode(s) (38.2 MP) landed AFTER the first `room-loaded` (frame 886) within a second — in the open. The neighbour PREFETCH is expected here (one ration per neighbouring room, by design; the hub's basement brings `ai_slop`); the player's own sheet or one of the room's placed characters is NOT — that is the first-room cover failing:

```text
   1.7MP  f    889  content://ambition_shared/__art/bundles/083043c3464124161c069efa866bfd7458fef6d4b7bb87e12692017c1311109b/runtime/full/sprites/interdimensional_gate_portal_spritesheet.png
   3.1MP  f    889  content://ambition_shared/__art/bundles/a91a145f2e041ad1a5c84686c42719195d0d0b4111e75e266e5fed4ba7c07630/runtime/full/sprites/shadow_dojo_hall_spritesheet.png
   4.4MP  f    889  content://ambition_shared/__art/bundles/083043c3464124161c069efa866bfd7458fef6d4b7bb87e12692017c1311109b/runtime/full/sprites/interdimensional_gate_ring_spritesheet.png
   1.0MP  f    889  content://ambition_shared/backgrounds/parallax_layers/boss_sky.png
   1.0MP  f    889  content://ambition_shared/backgrounds/parallax_layers/boss_far_backplate.png
   1.2MP  f    889  content://ambition_shared/__art/bundles/54727fa235e85b1f727c6a5707bf512f006c5b5adf43eb51eceb98aff561f6f4/runtime/full/sprites/history_congo_steamer_spritesheet.png
   1.6MP  f    889  content://ambition_shared/backgrounds/parallax_layers/boss_near_background.png
   1.0MP  f    889  content://ambition_shared/backgrounds/parallax_layers/boss_foreground.png
```

⚠ 69 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **15 of 100 notable decodes landed during SETTLED play** (17.4 MP) — more than 3s after the last room finished loading. Each one cost a frame.

Worst offenders by megapixels:

```text
   1.6MP  at 23.621s  content://ambition_shared/backgrounds/parallax_layers/military_tower_near_background.png
   1.6MP  at 23.651s  content://ambition_shared/backgrounds/parallax_layers/basement_near_background.png
   1.6MP  at 65.980s  content://ambition_shared/backgrounds/parallax_layers/eclipse_near_background.png
   1.6MP  at 68.760s  content://ambition_shared/backgrounds/parallax_layers/primeval_near_background.png
   1.0MP  at 23.604s  content://ambition_shared/backgrounds/parallax_layers/military_tower_far_backplate.png
   1.0MP  at 23.604s  content://ambition_shared/backgrounds/parallax_layers/military_tower_sky.png
   1.0MP  at 23.621s  content://ambition_shared/backgrounds/parallax_layers/military_tower_foreground.png
   1.0MP  at 23.636s  content://ambition_shared/backgrounds/parallax_layers/basement_sky.png
   1.0MP  at 23.666s  content://ambition_shared/backgrounds/parallax_layers/basement_far_backplate.png
   1.0MP  at 23.666s  content://ambition_shared/backgrounds/parallax_layers/basement_foreground.png
```

Textures decoded more than once:

```text
   2x  content://ambition_shared/backgrounds/parallax_layers/boss_sky.png
   2x  content://ambition_shared/backgrounds/parallax_layers/boss_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/boss_near_background.png
   2x  content://ambition_shared/backgrounds/parallax_layers/boss_foreground.png
   2x  content://ambition_shared/backgrounds/parallax_layers/creator_workshop_sky.png
   2x  content://ambition_shared/backgrounds/parallax_layers/creator_workshop_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/creator_workshop_near_background.png
   2x  content://ambition_shared/backgrounds/parallax_layers/military_tower_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/military_tower_sky.png
   2x  content://ambition_shared/backgrounds/parallax_layers/military_tower_near_background.png
   2x  content://ambition_shared/backgrounds/parallax_layers/military_tower_foreground.png
   2x  content://ambition_shared/backgrounds/parallax_layers/basement_sky.png
   2x  content://ambition_shared/backgrounds/parallax_layers/basement_near_background.png
   2x  content://ambition_shared/backgrounds/parallax_layers/basement_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/basement_foreground.png
```

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 804928 bytes

## Files in the local capture directory and shareable archive

Raw `perf.data` and `tracy.trace` are retained in the local capture
directory but omitted from the default shareable archive. Use
`--include-raw-data` to include them in the archive.

| file | contents | local | archived |
| --- | --- | --- | --- |
| `summary.md` | this file | yes | yes |
| `metadata.txt / metadata.json` | build, commit, host, and capture settings | yes | yes |
| `host-environment.txt` | CPU, GPU, DRM nodes, Vulkan ICDs, graphics env overrides | yes | yes |
| `timeline.md` | per-window perf symbols labelled with the game's own log markers | yes | yes |
| `frame_times.csv` | per-census-window frame-time percentiles | yes | yes |
| `frame_spikes.csv` | every frame over 33.4ms, with its wall-clock second | yes | yes |
| `frame_windows.csv` | the always-on 5s frame census | yes | yes |
| `camera_views.csv` | one row per camera per sample: role, target, size, layers | yes | yes |
| `view_totals.csv` | camera/active/world-rendering/offscreen counts per sample | yes | yes |
| `runtime_census.csv` | entity, archetype, component, body, and player counts | yes | yes |
| `draw_census.csv` | sprite/text/projection population and visibility | yes | yes |
| `render_target_census.csv` | offscreen image targets and their bytes | yes | yes |
| `render_diagnostics.csv` | Bevy per-pass CPU/GPU times and pipeline statistics | yes | yes |
| `portal_activity.csv` | portal capture rigs and the budget bounding them | yes | yes |
| `asset_activity.csv` | cumulative decode work and resident images | yes | yes |
| `image_decodes.csv` | every notable texture decode, with its path | yes | yes |
| `image_arrivals.csv` | images reaching Assets<Image> per census window | yes | yes |
| `world_events.csv` | room loads and session starts/ends, with game time | yes | yes |
| `schedule_census.csv` | registered system counts per sample | yes | yes |
| `schedule_phases.csv` | per-frame milliseconds in each main-schedule phase | yes | yes |
| `tracy_summary.md / tracy_zones.csv` | per-Bevy-system and per-render-pass zones | yes | yes |
| `tracy_zone_windows.csv` | the same zones bucketed into time windows | yes | yes |
| `tracy.trace` | the raw Tracy trace, for the GUI | yes | no |
| `alloc_by_span.csv` | perf_probe: allocations per Bevy system / tracing span | no | no |
| `churn_by_site.csv` | perf_probe: spawns, despawns, inserts, removes per source line | no | no |
| `changes_by_site.csv` | perf_probe: component and resource values marked changed, per source line | no | no |
| `perf_windows/` | one flat perf report per time slice | yes | yes |
| `perf_report.txt` | whole-run flat perf report | yes | yes |
| `perf-report-active.txt` | native symbols restricted to the live-match interval | no | no |
| `perf-report-active-by-dso.txt` | live-match-only shared-object CPU proportions | no | no |
| `perf-report-active-by-thread.txt` | live-match-only thread CPU proportions | no | no |
| `match-window.json` | primary pass live-start/end markers and native filter bounds | no | no |
| `tracy_diagnostic` | second launch: Tracy build, stderr, and diagnostic metadata | yes | yes |
| `perf-report-by-dso.txt` | which shared object owned the CPU | yes | yes |
| `game-stderr-stamped.txt` | the game's own log, stamped with seconds since launch | yes | yes |
| `perf.data` | the raw perf capture | yes | no |
