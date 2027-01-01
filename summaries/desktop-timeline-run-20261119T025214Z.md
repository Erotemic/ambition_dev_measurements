# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `b18365198531` on `main` |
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

69 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     20.3      64    20.1    10.3    34.7    58.9    534.0
     19.1      48    24.9    15.9    18.7   457.0    457.0
     24.7      50    27.3    16.1    98.0   270.2    270.2
     25.8       8   141.8   175.3   217.0   217.0    217.0
      6.8      12    26.5     5.6    52.0   192.7    192.7
     26.9       9   119.5   130.7   175.8   175.8    175.8
     63.4      35    26.9    15.9    51.5   158.3    158.3
     27.9      10    97.0    93.6   133.6   133.6    133.6
```

Full series: `frame_times.csv`.

60 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   42.632s     534.0 ms
   41.366s     457.0 ms
   46.958s     270.2 ms
   47.296s     224.8 ms
   47.595s     210.4 ms
   28.986s     194.1 ms
   48.390s     185.8 ms
   48.119s     182.9 ms
   47.855s     175.4 ms
   48.631s     149.1 ms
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
    1       17     True  central_hub_complex -> hall_of_characters
    2       71     True  hall_of_characters -> central_hub_complex
    3      119     True  central_hub_complex -> primeval_trailhead
    4       44     True  primeval_trailhead -> primeval_treetops
    5       45     True  primeval_treetops -> primeval_canopy
```

Frames over 33.4 ms AFTER the last transition was logged (t=99.625s): **0**.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

⛔ **THE SPIKE LOG HIT ITS 60-LINE CAP, so this count is a FLOOR, not a total.** Percentile summaries continued; the per-frame lines did not.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 1223 images / 441.7 MP in total; 100 were notable enough to print.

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
      5.8        4       3      1       0      1
      8.8        4       3      1       0      1
     11.8        4       3      1       0      1
     14.8        4       3      1       0      1
     17.9        4       3      1       0      1
     21.4        6       4      1       1      1
     24.7       11       5      1       2      1
     27.9       11       7      1       4      1
     31.0       11       5      1       2      1
     34.2       11       5      1       2      1
     37.3       11       7      1       4      1
     40.5       11       5      1       2      1
     43.6       11       7      1       4      1
     46.7       11       5      1       2      1
     49.9       11       7      1       4      1
     53.0       11       7      1       4      1
     56.1       11       7      1       4      1
     59.2       11       5      1       2      1
     62.4       11       9      1       6      1
     65.4        8       6      1       3      1
     68.5        8       6      1       3      1
     71.5        5       3      1       0      1
     74.5        7       3      1       0      1
     77.5        7       3      1       0      1
```

Peak world-rendering cameras: **1** at t=5.8s.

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

Peak active portal capture rigs: **0** of 0 at t=5.8s.

```text
        t  rigs  active  budget
      5.8     0       0  captures<=2
     10.8     0       0  captures<=2
     15.8     0       0  captures<=2
     21.4     0       0  captures<=2
     26.9     0       0  captures<=2
     32.0     0       0  captures<=2
     37.3     0       0  captures<=2
     42.5     0       0  captures<=2
     47.8     0       0  captures<=2
     53.0     0       0  captures<=2
     58.2     0       0  captures<=2
     63.4     0       0  captures<=2
     68.5     0       0  captures<=2
     73.5     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **6** (largest dimension 576px) at t=24.7s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       2048        1740        0        0
       end      32768        2624       13        1
      peak      32768        2624      538        1
```

Entity count rose by 30720 and then held flat at 32768 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **16464** (302 visible), text2d 35, per-view projections 12 at t=24.7s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **4163** in 37 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         1.465          2.436       68  render/msaa_writeback/elapsed_gpu
         0.895          3.068       69  render/ui/elapsed_gpu
         0.573          0.755       68  render/upscaling/elapsed_gpu
         0.522          0.855       55  render/main_opaque_pass_2d/elapsed_gpu
         0.019          0.048       69  render/ui/elapsed_cpu
         0.016          0.188       55  render/main_opaque_pass_2d/elapsed_cpu
         0.004          0.018       68  render/msaa_writeback/elapsed_cpu
         0.004          0.011       68  render/upscaling/elapsed_cpu
         0.002          0.003       69  render/main_transparent_pass_2d/elapsed_gpu
         0.001          0.004       69  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   1024529.797    4782168.000       69  render/ui/fragment_shader_invocations
    248230.982     332928.000       55  render/main_opaque_pass_2d/fragment_shader_invocations
       655.246        994.000       69  render/ui/vertex_shader_invocations
       326.638        496.000       69  render/ui/clipper_primitives_out
       326.638        496.000       69  render/ui/clipper_invocations
         4.000          4.000       55  render/main_opaque_pass_2d/vertex_shader_invocations
         2.000          2.000       55  render/main_opaque_pass_2d/clipper_invocations
         2.000          2.000       55  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000       69  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000       69  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000       69  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000       69  render/main_transparent_pass_2d/clipper_primitives_out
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
   91771.2         1 91771249.4 91771249.4   100%  bevy_app
   91637.3         1 91637325.6 91637325.6   100%  render thread
   89323.0       929   96149.6 4631235.7     5%  update
   86890.5       929   93531.2 4558518.0     5%  main app
   86883.2       929   93523.3 4558509.7     5%  schedule{name=Main}
   62438.5       929   67210.5 1600763.2     3%  schedule{name=PreUpdate}
   60095.9       929   64688.9 1539348.9     3%  system{name="bevy_ggrs::schedule_systems::run_ggrs_schedules<bevy_ggrs::GgrsConfig<ambitio
   59715.6      2583   23118.7  816677.7     1%  ggrs{name="HandleRequests"}
   59679.8      2583   23104.8  816646.5     1%  schedule{name="AdvanceWorld"}
   59646.4      2583   23091.9  816627.6     1%  schedule{name=AdvanceWorld}
   59486.4      2583   23030.0  816536.7     1%  system{name="<bevy_ggrs::GgrsPlugin<bevy_ggrs::GgrsConfig<ambition_platformer2d_rollback_g
   59461.4      2583   23020.3  816514.1     1%  schedule{name=GgrsSchedule}
   18070.6      2583    6996.0   26966.1     0%  system{name="ambition_platformer2d_actor_monolith::body::actors::update::integrate_sim_bod
   14989.2       929   16134.8 4271493.1    28%  schedule{name=Update}
    9823.8       929   10574.6  384257.5     4%  sub app{name=RenderApp}
    9809.6       929   10559.3  384246.5     4%  schedule{name=RenderRecovery}
    9727.7       929   10471.1  384131.7     4%  system{name="bevy_render::run_render_schedule"}
    9693.0       929   10433.8  384063.8     4%  schedule{name=Render}
    5034.1         1 5034058.3 5034058.3   100%  plugin build{plugin="ambition_app::app::plugins::AmbitionGameSimulationPlugin"}
    4745.4       929    5108.1  205990.0     4%  schedule{name=PostUpdate}
    3970.5       929    4274.0  200872.9     5%  system{name="bevy_render::renderer::render_system"}
    3966.8       929    4270.0  200867.7     5%  main_render_schedule
    3775.7       929    4064.2  199178.6     5%  schedule{name=RenderGraph}
    3186.3       929    3429.8 3180743.8   100%  system{name="ambition_platformer2d_provider::lifecycle::prepare_candidate_platformer_sessi
    2762.4      2583    1069.5    4718.6     0%  system{name="ambition_combat::targeting::select_actor_targets"}
    2597.1         1 2597133.5 2597133.5   100%  plugin build{plugin="ambition_content::provider::AmbitionExperiencePlugin"}
    2540.8      2583     983.7    3321.2     0%  system{name="ambition_platformer2d_actor_monolith::body::perception::collect_perception_pe
    2421.2       929    2606.2  344945.2    14%  sub app{name=RenderExtractApp}
    2071.3       929    2229.6   22623.2     1%  system{name="bevy_core_pipeline::schedule::camera_driver"}
    2006.1         1 2006093.9 2006093.9   100%  plugin cleanup
    1998.2         1 1998193.9 1998193.9   100%  plugin cleanup{plugin="bevy_rich_text3d::Text3dPlugin"}
    1993.2      2583     771.7    2865.9     0%  system{name="ambition_platformer2d_actor_monolith::body::actors::update::tick_actor_brains
    1965.4      3610     544.4   15621.2     1%  schedule{name=Core2d}
    1904.6    464780       4.1   23619.3     1%  multithreaded executor
    1770.2       929    1905.5   57456.7     3%  schedule{name=Last}
    1742.0       929    1875.2  115392.6     7%  schedule{name=ExtractSchedule}
    1587.1         1 1587063.8 1587063.8   100%  plugin build{plugin="ambition_content::plugin::AmbitionContentPlugin"}
    1480.0       929    1593.2  194557.6    13%  system{name="bevy_core_pipeline::schedule::submit_pending_command_buffers"}
    1460.3      2583     565.4   11159.0     1%  system{name="ambition_combat::extension::contact::facts::queue_body_contacts"}
    1366.8         1 1366811.4 1366811.4   100%  plugin build{plugin="ambition_content::bosses::AmbitionBossContentPlugin"}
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
   84691.8      91262.7       929   11830.4  update
   82332.0      88719.8       929   10036.4  main app
   82324.7      88711.9       929   10031.0  schedule{name=Main}
   60837.8      65558.0       929    1058.4  schedule{name=PreUpdate}

Full report: `tracy_summary.md`. Raw `tracy.trace`: local capture directory only.

## Which phase of the frame owned the time

Mean milliseconds per frame over 2509 frames, summing to 28.61ms:

```text
   16.44 ms   57.5%  PreUpdate
    5.59 ms   19.6%  outside
    3.47 ms   12.1%  Update
    1.91 ms    6.7%  PostUpdate
    0.55 ms    1.9%  Last
    0.35 ms    1.2%  RunFixedMainLoop
    0.19 ms    0.7%  First
    0.06 ms    0.2%  SpawnScene
    0.05 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
   16.44    38.90     2.37   PreUpdate
    5.59    11.48     2.05   outside
    3.47     7.16     2.07   Update
    1.91     4.80     2.51   PostUpdate
    0.55     1.20     2.16   Last
    0.35     0.71     2.03   RunFixedMainLoop
    0.19     0.49     2.58   First
    0.06     0.12     2.24   SpawnScene
    0.05     0.09     1.88   StateTransition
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
  99.6%  the game itself
   0.4%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 99.6%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  90.9%  game binary + its Rust/C deps
   7.6%  kernel
   1.4%  GPU driver / graphics stack
   0.1%  audio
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
     2.76%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::layered::Grid>::near
     2.07%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::ledge_grab::runtime::probe_ledge_grab_in_frame
     1.74%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe
     1.71%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::MaterialCastCells>::polygon_axis_contact
     1.57%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::MaterialCast>::cells
     1.37%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms
     1.36%  Async Compute T  libc.so.6                      [.] __memmove_avx_unaligned_erms
     1.32%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero
     1.24%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::frame::material_cast::closest_polygons
     1.19%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::movement::update_body_with_frame_clusters
     1.17%  Async Compute T  ambition_game_bin              [.] <alloc::vec::into_iter::IntoIter<glam::f64::dvec3::DVec3> as core::iter::traits::iterator::Iterator>::try_fold::<core::option::Option<(g
     1.16%  ambition_game_b  ambition_game_bin              [.] ambition_combat::targeting::select_actor_targets
     1.16%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::movement::kernel::apply_world_hazard_gate
     1.14%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::frame::thread::validate_volume_bounds
     1.10%  Async Compute T  ambition_game_bin              [.] _mi_page_malloc_zero
     1.05%  IO Task Pool (0  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read
     1.03%  ambition_game_b  [unknown]                      [.] 0000000000000000
     1.02%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::movement::collision::hazard_contact_on_path
     0.82%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::movement::collision::touching_rebound_aabb
     0.80%  ambition_game_b  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::MaterialCastCells>::polygon_axis_contact
     0.80%  IO Task Pool (1  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read
     0.75%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::frame::material_cast::primitive_cast
     0.74%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::similarity::Sim2>::from_wide_translation
     0.72%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run
     0.72%  ambition_game_b  ambition_game_bin              [.] <ambition_platformer2d_core::world::SurfaceChain as ambition_platformer2d_core::layered::Spatial>::swept_bounds
     0.72%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::movement::collision::material_axis_hits
     0.69%  ambition_game_b  ambition_game_bin              [.] <ambition_entity_catalog::MoveSpec>::strike_reach
     0.59%  Async Compute T  ambition_game_bin              [.] floorf
     0.58%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::similarity::Sim2>::admits_resolution
     0.58%  Async Compute T  ambition_game_bin              [.] mi_free
     0.57%  Async Compute T  ambition_game_bin              [.] <alloc::vec::Vec<glam::f64::dvec3::DVec3> as alloc::vec::spec_from_iter_nested::SpecFromIterNested<glam::f64::dvec3::DVec3, core::iter::
     0.55%  Compute Task Po  [kernel.kallsyms]              [k] syscall_return_via_sysret
     0.54%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::cell::MaterialCell>::at
     0.52%  ambition_game_b  [kernel.kallsyms]              [k] lru_cache_add
     0.51%  ambition_game_b  ambition_game_bin              [.] <ambition_platformer2d_core::layered::Grid>::near
```

## Assets and render resources

- Decoded images: 113 → 1232 (462.2 MP, 1848.7 MB of decode work).
- Images resident at end: 311.
- **Resident image BYTES at end: 1767.0 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 18 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **573 images (279.2 MP)** at 21.6s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 956) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⚠ 28 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **15 of 100 notable decodes landed during SETTLED play** (17.4 MP) — more than 3s after the last room finished loading. Each one cost a frame.

Worst offenders by megapixels:

```text
   1.6MP  at 23.409s  content://ambition_shared/backgrounds/parallax_layers/military_tower_near_background.png
   1.6MP  at 23.421s  content://ambition_shared/backgrounds/parallax_layers/basement_near_background.png
   1.6MP  at 66.109s  content://ambition_shared/backgrounds/parallax_layers/eclipse_near_background.png
   1.6MP  at 68.881s  content://ambition_shared/backgrounds/parallax_layers/primeval_near_background.png
   1.0MP  at 23.360s  content://ambition_shared/backgrounds/parallax_layers/military_tower_sky.png
   1.0MP  at 23.383s  content://ambition_shared/backgrounds/parallax_layers/military_tower_foreground.png
   1.0MP  at 23.384s  content://ambition_shared/backgrounds/parallax_layers/military_tower_far_backplate.png
   1.0MP  at 23.421s  content://ambition_shared/backgrounds/parallax_layers/basement_far_backplate.png
   1.0MP  at 23.421s  content://ambition_shared/backgrounds/parallax_layers/basement_sky.png
   1.0MP  at 23.421s  content://ambition_shared/backgrounds/parallax_layers/basement_foreground.png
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
   2x  content://ambition_shared/backgrounds/parallax_layers/military_tower_sky.png
   2x  content://ambition_shared/backgrounds/parallax_layers/military_tower_foreground.png
   2x  content://ambition_shared/backgrounds/parallax_layers/military_tower_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/military_tower_near_background.png
   2x  content://ambition_shared/backgrounds/parallax_layers/basement_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/basement_sky.png
   2x  content://ambition_shared/backgrounds/parallax_layers/basement_foreground.png
   2x  content://ambition_shared/backgrounds/parallax_layers/basement_near_background.png
```

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 729160 bytes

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
