# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `1f52c6dffd59` on `main` |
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

## Profiling resources

| setting | value |
| --- | --- |
| build jobs | <cargo default> |
| memory scope | disabled |
| scope RAM limit (MiB) | 0 |
| Tracy runtime budget (MiB) | auto |
| Tracy game RAM limit (MiB) | 7908 |
| Tracy collector RAM limit (MiB) | 3954 |
| collector save threshold | 9% of system RAM |
| exporter RAM limit (MiB) | auto |

Tracy runtime scopes, when enabled, cover the launched game and collector
separately after compilation. Attached games are outside these scopes.
Limits and scope results are in `tracy-runtime-memory.txt`; host memory
snapshots are in `memory-*.txt`.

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

75 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     29.8      62    20.7    10.6    39.2    52.0    521.8
     28.6      52    22.5    14.5    17.1    20.9    429.6
     35.1      18    64.0    34.2   183.2   246.3    246.3
     16.3      14    23.2     4.6    47.6   195.1    195.1
     32.0      39    27.3    22.3    39.9   121.5    121.5
     30.9      36    29.5    20.7    91.8   116.8    116.8
     36.1      19    51.1    43.5    83.8   116.3    116.3
     73.8      28    37.5    33.9    49.2    95.5     95.5
```

Full series: `frame_times.csv`.

60 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   37.474s     521.8 ms
   36.216s     429.6 ms
   42.196s     246.3 ms
   23.859s     196.4 ms
   42.477s     183.2 ms
   42.726s     173.4 ms
   42.916s     125.8 ms
   37.630s     124.7 ms
   39.134s     121.1 ms
   39.629s     105.2 ms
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
    2       38     True  hall_of_characters -> central_hub_complex
    3      122     True  central_hub_complex -> primeval_trailhead
    4       54     True  primeval_trailhead -> primeval_treetops
    5       46     True  primeval_treetops -> primeval_canopy
```

Frames over 33.4 ms AFTER the last transition was logged (t=96.632s): **0**.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

⛔ **THE SPIKE LOG HIT ITS 60-LINE CAP, so this count is a FLOOR, not a total.** Percentile summaries continued; the per-frame lines did not.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 1236 images / 462.4 MP in total; 100 were notable enough to print.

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
     15.3        4       3      1       0      1
     18.3        4       3      1       0      1
     21.3        4       3      1       0      1
     24.4        4       3      1       0      1
     27.4        4       3      1       0      1
     30.9        6       4      1       1      1
     34.0        8       6      1       3      1
     37.1       11       5      1       2      1
     40.2       11       7      1       4      1
     43.2       11       3      1       0      1
     46.3       11       3      1       0      1
     49.3       11       3      1       0      1
     52.4       11       3      1       0      1
     55.4       11       7      1       4      1
     58.5       11       5      1       2      1
     61.6       11       5      1       2      1
     64.7       11       5      1       2      1
     67.7       11       3      1       0      1
     70.8       11       5      1       2      1
     73.8        8       6      1       3      1
     76.9        8       6      1       3      1
     79.9        8       6      1       3      1
     82.9        7       5      1       2      1
     86.0        7       3      1       0      1
     89.0        7       3      1       0      1
     92.0        7       3      1       0      1
```

Peak world-rendering cameras: **1** at t=15.3s.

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

Peak active portal capture rigs: **0** of 0 at t=15.3s.

```text
        t  rigs  active  budget
     15.3     0       0  captures<=2
     21.3     0       0  captures<=2
     27.4     0       0  captures<=2
     34.0     0       0  captures<=2
     40.2     0       0  captures<=2
     46.3     0       0  captures<=2
     52.4     0       0  captures<=2
     58.5     0       0  captures<=2
     64.7     0       0  captures<=2
     70.8     0       0  captures<=2
     76.9     0       0  captures<=2
     82.9     0       0  captures<=2
     89.0     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **6** (largest dimension 576px) at t=35.1s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       2048        1771        0        0
       end      32768        2684       13        1
      peak      32768        2684      538        1
```

Entity count rose by 30720 and then held flat at 32768 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **16461** (326 visible), text2d 100, per-view projections 25 at t=61.6s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **4216** in 37 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         1.349          2.140       74  render/msaa_writeback/elapsed_gpu
         0.857          3.111       75  render/ui/elapsed_gpu
         0.537          0.828       74  render/upscaling/elapsed_gpu
         0.406          0.834       61  render/main_opaque_pass_2d/elapsed_gpu
         0.021          0.055       75  render/ui/elapsed_cpu
         0.017          0.043       61  render/main_opaque_pass_2d/elapsed_cpu
         0.005          0.020       74  render/msaa_writeback/elapsed_cpu
         0.004          0.011       74  render/upscaling/elapsed_cpu
         0.002          0.003       75  render/main_transparent_pass_2d/elapsed_gpu
         0.001          0.004       75  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   1028662.507    4782168.000       75  render/ui/fragment_shader_invocations
    240207.213     332928.000       61  render/main_opaque_pass_2d/fragment_shader_invocations
       696.107       2462.000       75  render/ui/vertex_shader_invocations
       347.067       1230.000       75  render/ui/clipper_primitives_out
       347.067       1230.000       75  render/ui/clipper_invocations
         4.000          4.000       61  render/main_opaque_pass_2d/vertex_shader_invocations
         2.000          2.000       61  render/main_opaque_pass_2d/clipper_invocations
         2.000          2.000       61  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000       75  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000       75  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000       75  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000       75  render/main_transparent_pass_2d/clipper_primitives_out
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
    5517.0         1 5516977.7 5516977.7   100%  plugin build{plugin="ambition_app::app::plugins::AmbitionGameSimulationPlugin"}
    2564.3         1 2564289.3 2564289.3   100%  plugin build{plugin="ambition_content::provider::AmbitionExperiencePlugin"}
    1957.6         1 1957568.3 1957568.3   100%  plugin cleanup
    1955.0         1 1955002.9 1955002.9   100%  plugin cleanup{plugin="bevy_rich_text3d::Text3dPlugin"}
    1426.6         1 1426601.1 1426601.1   100%  plugin build{plugin="ambition_content::plugin::AmbitionContentPlugin"}
    1186.5         1 1186480.7 1186480.7   100%  plugin build{plugin="ambition_content::bosses::AmbitionBossContentPlugin"}
    1184.3         1 1184256.8 1184256.8   100%  plugin build{plugin="ambition_content::bosses::specials::BossSpecialContentPlugin"}
     782.8         1  782825.9  782825.9   100%  plugin build{plugin="ambition_app::app::plugins::AmbitionGamePresentationPlugin"}
     754.0         1  754040.0  754040.0   100%  plugin build{plugin="ambition_platformer2d_audio::plugin::Platformer2dAudioPlugin"}
     753.5         1  753465.4  753465.4   100%  plugin build{plugin="ambition_audio::output::AmbitionAudioBackendPlugin"}
     753.4         1  753394.6  753394.6   100%  plugin build{plugin="bevy_kira_audio::AudioPlugin"}
     528.7         1  528668.9  528668.9   100%  plugin build{plugin="bevy_render::RenderPlugin"}
     422.6         2  211282.8  422564.3   100%  asset loading{loader="ambition_audio::bank_asset::SfxBankLoader" asset="content://ambition
     327.4         4   81852.7  280205.0    86%  asset loading{loader="bevy_ecs_ldtk::assets::ldtk_project::LdtkProjectLoader" asset="game:
     148.7         1  148692.5  148692.5   100%  plugin build{plugin="bevy_diagnostic::DiagnosticsPlugin"}
     101.4         1  101407.7  101407.7   100%  plugin build{plugin="ambition_platformer2d_rollback_ggrs::AmbitionRollbackPlugin"}
      84.2         1   84238.2   84238.2   100%  plugin build{plugin="ambition_demo_mary_o::provider::MaryOExperiencePlugin"}
      64.6         4   16150.5   46965.5    73%  asset loading{loader="bevy_ecs_ldtk::assets::ldtk_project::LdtkProjectLoader" asset="game:
      59.1         4   14773.7   58919.5   100%  asset loading{loader="bevy_ecs_ldtk::assets::ldtk_project::LdtkProjectLoader" asset="game:
      56.5         4   14131.7   36667.4    65%  asset loading{loader="bevy_ecs_ldtk::assets::ldtk_project::LdtkProjectLoader" asset="game:
      54.4         4   13598.7   52540.1    97%  asset loading{loader="bevy_ecs_ldtk::assets::ldtk_project::LdtkProjectLoader" asset="game:
      49.9         1   49906.1   49906.1   100%  plugin build{plugin="bevy_core_pipeline::CorePipelinePlugin"}
      48.3         1   48315.0   48315.0   100%  plugin build{plugin="bevy_core_pipeline::mip_generation::MipGenerationPlugin"}
      47.4         1   47410.4   47410.4   100%  plugin build{plugin="bevy_winit::WinitPlugin"}
      46.3         1   46302.7   46302.7   100%  plugin build{plugin="ambition_demo_sanic::provider::SanicExperiencePlugin"}
      40.9         5    8175.8   40813.6   100%  asset loading{loader="bevy_ecs_ldtk::assets::ldtk_project::LdtkProjectLoader" asset="game:
      30.9         1   30886.8   30886.8   100%  plugin finish
      29.5         1   29501.9   29501.9   100%  plugin build{plugin="ambition_demo_smash::SmashExperiencePlugin"}
      22.5         1   22475.1   22475.1   100%  system{name="bevy_diagnostic::system_information_diagnostics_plugin::internal::setup_syste
      17.3         4    4326.0    9991.9    58%  asset loading{loader="bevy_ecs_ldtk::assets::ldtk_project::LdtkProjectLoader" asset="game:
      16.9         5    3384.4   14396.0    85%  asset loading{loader="bevy_ecs_ldtk::assets::ldtk_project::LdtkProjectLoader" asset="game:
      14.5         1   14473.0   14473.0   100%  system{name="ambition_render::rendering::bubble_shield::build_bubble_shield_sprite"}
      14.0         1   14002.6   14002.6   100%  plugin build{plugin="ambition_app::app::sim_resources::AmbitionGameSimulationSetupPlugin"}
      12.0         1   11996.0   11996.0   100%  plugin finish{plugin="bevy_render::RenderPlugin"}
      11.6         1   11623.0   11623.0   100%  plugin finish{plugin="ambition_platformer2d_runtime::combat_schedule::CombatSchedulePlugin
      10.3         1   10253.7   10253.7   100%  plugin build{plugin="bevy_gilrs::GilrsPlugin"}
       8.3         2    4170.0    8339.6   100%  asset loading{loader="bevy_shader::shader::ShaderLoader" asset="embedded://bevy_render/mat
       8.2         2    4099.3    8197.8   100%  asset loading{loader="bevy_shader::shader::ShaderLoader" asset="embedded://bevy_render/bin
       6.9         1    6880.6    6880.6   100%  plugin build{plugin="bevy_app::task_pool_plugin::TaskPoolPlugin"}
       6.3         1    6287.8    6287.8   100%  plugin build{plugin="ambition_content::presentation::AmbitionPresentationPlugin"}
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
      47.2      15735.3         4       0.8  asset loading{loader="bevy_ecs_ldtk::assets::ldtk_project::LdtkProjectLoader" asset="game:
      19.9       6619.8         4       1.0  asset loading{loader="bevy_ecs_ldtk::assets::ldtk_project::LdtkProjectLoader" asset="game:
      17.6       5878.8         4       1.2  asset loading{loader="bevy_ecs_ldtk::assets::ldtk_project::LdtkProjectLoader" asset="game:
       7.3       2437.3         4       0.9  asset loading{loader="bevy_ecs_ldtk::assets::ldtk_project::LdtkProjectLoader" asset="game:

Full report: `tracy_summary.md`. Raw `tracy.trace`: local capture directory only.

## Which phase of the frame owned the time

Mean milliseconds per frame over 3373 frames, summing to 22.76ms:

```text
   11.67 ms   51.3%  PreUpdate
    4.64 ms   20.4%  outside
    3.53 ms   15.5%  Update
    1.89 ms    8.3%  PostUpdate
    0.47 ms    2.1%  Last
    0.29 ms    1.3%  RunFixedMainLoop
    0.17 ms    0.7%  First
    0.05 ms    0.2%  SpawnScene
    0.04 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
   11.67    34.79     2.98   PreUpdate
    4.64     9.99     2.15   outside
    3.53     7.48     2.12   Update
    1.89     5.01     2.65   PostUpdate
    0.47     0.95     2.01   Last
    0.29     0.57     1.99   RunFixedMainLoop
    0.17     0.43     2.55   First
    0.05     0.11     2.16   SpawnScene
    0.04     0.08     2.10   StateTransition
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
  99.5%  the game itself
   0.6%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 99.5%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  90.8%  game binary + its Rust/C deps
   7.6%  kernel
   1.5%  GPU driver / graphics stack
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
     3.32%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::layered::Grid>::near
     2.09%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::ledge_grab::runtime::probe_ledge_grab_in_frame
     1.97%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe
     1.41%  ambition_game_b  ambition_game_bin              [.] ambition_combat::targeting::select_actor_targets
     1.37%  Async Compute T  libc.so.6                      [.] __memmove_avx_unaligned_erms
     1.32%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::MaterialCast>::cells
     1.29%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero
     1.19%  ambition_game_b  [unknown]                      [.] 0000000000000000
     1.18%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms
     1.12%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::frame::material_cast::closest_polygons
     1.09%  Compute Task Po  [unknown]                      [.] 0000000000000000
     1.08%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::frame::thread::validate_volume_bounds
     1.07%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::MaterialCastCells>::polygon_axis_contact
     1.07%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::movement::update_body_with_frame_clusters
     1.06%  Async Compute T  ambition_game_bin              [.] _mi_page_malloc_zero
     0.95%  Compute Task Po  ambition_game_bin              [.] _mi_page_malloc_zero
     0.94%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::cell::MaterialCell>::bounds
     0.91%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run
     0.72%  IO Task Pool (0  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read
     0.72%  Compute Task Po  libc.so.6                      [.] __memmove_avx_unaligned_erms
     0.71%  Async Compute T  ambition_game_bin              [.] mi_free
     0.71%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::similarity::Sim2>::from_wide_translation
     0.70%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::movement::collision::material_axis_hits
     0.67%  IO Task Pool (1  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read
     0.65%  Async Compute T  ambition_game_bin              [.] floorf
     0.61%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::similarity::Sim2>::admits_resolution
     0.60%  Compute Task Po  [kernel.kallsyms]              [k] syscall_return_via_sysret
     0.57%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::frame::material_cast::primitive_cast
     0.55%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::cell::MaterialCell>::at
     0.55%  ambition_game_b  ambition_game_bin              [.] mi_free
     0.52%  ambition_game_b  ambition_game_bin              [.] <ambition_entity_catalog::MoveSpec>::strike_reach
     0.51%  Compute Task Po  ambition_game_bin              [.] <ambition_platformer2d_core::world::SurfaceChain as ambition_platformer2d_core::layered::Spatial>::swept_bounds
     0.49%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor
     0.44%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::movement::collision::sweep_player_axis_clusters
     0.44%  Compute Task Po  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::MaterialCastCells>::polygon_axis_contact
```

## Assets and render resources

- Decoded images: 116 → 1239 (462.9 MP, 1851.7 MB of decode work).
- Images resident at end: 313.
- **Resident image BYTES at end: 1849.5 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 22 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **477 images (204.4 MP)** at 31.0s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 943) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⚠ 29 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **15 of 100 notable decodes landed during SETTLED play** (17.4 MP) — more than 3s after the last room finished loading. Each one cost a frame.

Worst offenders by megapixels:

```text
   1.6MP  at 33.297s  content://ambition_shared/backgrounds/parallax_layers/military_tower_near_background.png
   1.6MP  at 33.345s  content://ambition_shared/backgrounds/parallax_layers/basement_near_background.png
   1.6MP  at 77.379s  content://ambition_shared/backgrounds/parallax_layers/eclipse_near_background.png
   1.6MP  at 80.192s  content://ambition_shared/backgrounds/parallax_layers/primeval_near_background.png
   1.0MP  at 33.270s  content://ambition_shared/backgrounds/parallax_layers/military_tower_sky.png
   1.0MP  at 33.270s  content://ambition_shared/backgrounds/parallax_layers/military_tower_far_backplate.png
   1.0MP  at 33.297s  content://ambition_shared/backgrounds/parallax_layers/military_tower_foreground.png
   1.0MP  at 33.330s  content://ambition_shared/backgrounds/parallax_layers/basement_far_backplate.png
   1.0MP  at 33.330s  content://ambition_shared/backgrounds/parallax_layers/basement_sky.png
   1.0MP  at 33.345s  content://ambition_shared/backgrounds/parallax_layers/basement_foreground.png
```

Textures decoded more than once:

```text
   2x  content://ambition_shared/backgrounds/parallax_layers/boss_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/boss_sky.png
   2x  content://ambition_shared/backgrounds/parallax_layers/boss_foreground.png
   2x  content://ambition_shared/backgrounds/parallax_layers/boss_near_background.png
   2x  content://ambition_shared/backgrounds/parallax_layers/creator_workshop_sky.png
   2x  content://ambition_shared/backgrounds/parallax_layers/creator_workshop_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/creator_workshop_near_background.png
   2x  content://ambition_shared/backgrounds/parallax_layers/military_tower_sky.png
   2x  content://ambition_shared/backgrounds/parallax_layers/military_tower_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/military_tower_foreground.png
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
- `perf.data`: 895560 bytes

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
