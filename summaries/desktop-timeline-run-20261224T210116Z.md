# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `f5897f70fbe8` on `main` |
| working tree | DIRTY — the binary is not this commit alone |
| cargo profile | `profiling` (`target/profiling`) |
| cargo features | `<none>` |
| executable | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin` |
| capture target | `direct-built-binary` |
| package / bin | `ambition_app` / `ambition_game_bin` |
| rust target | `x86_64-unknown-linux-gnu` |
| rustc | `rustc 1.100.0 (0ef1bc386 2026-11-09)` |
| capture mode | `timeline-run` |
| run command | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin ` |
| host | `toothbrush` |
| kernel | `Linux toothbrush 6.8.0-155-generic #155-Ubuntu SMP PREEMPT_DYNAMIC Wed Dec  2 12:32:28 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux` |
| workload census | on at 1 Hz |
| headless | no |
| scenario | `n/a` |

Release-level optimization with symbols and line tables kept, so this
is representative of shipped runtime performance and still attributable.

- model name	: 11th Gen Intel(R) Core(TM) i9-11900K @ 3.50GHz
- logical_cpus=16
- MemTotal:       131727464 kB

## Profiling resources

| setting | value |
| --- | --- |
| build jobs | <cargo default> |
| memory scope | disabled |
| scope RAM limit (MiB) | 0 |
| Tracy runtime budget (MiB) | auto |
| Tracy game RAM limit (MiB) | ? |
| Tracy collector RAM limit (MiB) | ? |
| collector save threshold | 10% of system RAM |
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
AdapterInfo { name: "NVIDIA GeForce RTX 3090", vendor: 4318, device: 8708, device_type: DiscreteGpu, device_pci_bus_id: "0000:01:00.0", driver: "NVIDIA", driver_info: "595.112.07", backend: Vulkan, subgroup_min_size: 32, subgroup_max_size: 32, transient_saves_memory: false }
```

Hardware rendering was available and used.

## Session

Observed span of the game's own log: **194.4s**.

## Frame time

178 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     13.0      58    53.5    10.4    51.3   215.3   2133.9
      9.9      19    69.5     8.5    16.0  1161.8   1161.8
    118.3       7   235.9   177.4   593.5   593.5    593.5
    115.7       8   143.9   125.1   336.4   336.4    336.4
     15.0      60    16.8    11.3    24.7    37.8    261.2
     23.1      27    37.7    21.5   186.1   225.6    225.6
    119.3       6   163.4   192.7   204.7   204.7    204.7
    116.7       8   126.0   128.7   202.2   202.2    202.2
```

Full series: `frame_times.csv`.

60 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   20.815s    2134.1 ms
   17.745s    1161.7 ms
  122.997s     336.0 ms
   22.463s     261.2 ms
   30.308s     225.8 ms
   18.629s     215.1 ms
  123.312s     188.9 ms
   30.538s     186.1 ms
   11.602s     153.5 ms
   56.028s     127.7 ms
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
    1        0     True  central_hub_complex -> central_hub_complex
    2       48     True  central_hub_complex -> frontier_landing_pad
    3        0     True  frontier_landing_pad -> frontier_main_street
    4        0     True  frontier_main_street -> frontier_refinery
    5        0     True  frontier_refinery -> frontier_main_street
    6        0     True  frontier_main_street -> frontier_landing_pad
    7        0     True  frontier_landing_pad -> frontier_clinker_railhead
    8        0     True  frontier_clinker_railhead -> frontier_clinker_row
    9        0     True  frontier_clinker_row -> frontier_clinker_yard
   10        0     True  frontier_clinker_yard -> frontier_belt
```

Frames over 33.4 ms AFTER the last transition was logged (t=75.074s): **22**, worst 336.0 ms.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

⛔ **THE SPIKE LOG HIT ITS 60-LINE CAP, so this count is a FLOOR, not a total.** Percentile summaries continued; the per-frame lines did not.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 1515 images / 713.7 MP in total; 173 were notable enough to print.

```text
ordered by: frame
before central_hub_complex: 20 image(s), 77.9 MP
  character-sheet          5    41.8 MP
  unknown                  5     9.8 MP
  parallax                 4     9.7 MP
  fx-sheet                 3     6.6 MP
  character-parts          1     5.1 MP
  vanity-card              2     4.9 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      2.1        5       3      1       0      1
     13.0        7       4      1       1      1
     21.0        7       4      1       1      1
     29.1        6       3      1       0      1
     37.1        6       4      1       0      1
     45.2        6       3      1       0      1
     53.2        6       3      1       0      1
     61.3        6       3      1       0      1
     69.3        6       3      1       0      1
     77.4        6       3      1       0      1
     85.4        6       3      1       0      1
     93.5        6       3      1       0      1
    101.5        6       3      1       0      1
    109.6        6       3      1       0      1
    118.3        6       3      1       0      1
    126.5        6       3      1       0      1
    134.7        6       3      1       0      1
    142.9        6       3      1       0      1
    151.1        6       3      1       0      1
    159.3        6       3      1       0      1
    167.3        6       3      1       0      1
    175.4        6       3      1       0      1
    183.5        6       3      1       0      1
```

Peak world-rendering cameras: **1** at t=2.1s.

The world was drawn **once** per frame throughout: one active
world-rendering camera, no portal capture and no second view. Repeated
world rendering is not what this run's frame cost is.

Distinct cameras seen, by role:

```text
             hud  Front HUD Camera
      local_view  Card view camera, Main Camera
       offscreen  rigged impostor camera, rigged impostor unpremultiply camera, room front field camera
           other  Cube pause camera, Cube scrim display camera, Developer Panel Camera
```

Per-sample rows: `camera_views.csv`.

## Portal and offscreen workload

Peak active portal capture rigs: **0** of 0 at t=2.1s.

```text
        t  rigs  active  budget
      2.1     0       0  captures<=2
     19.0     0       0  captures<=4
     33.1     0       0  captures<=4
     47.2     0       0  captures<=4
     61.3     0       0  captures<=4
     75.4     0       0  captures<=4
     89.5     0       0  captures<=4
    103.6     0       0  captures<=4
    118.3     0       0  captures<=4
    132.7     0       0  captures<=4
    147.0     0       0  captures<=4
    161.3     0       0  captures<=4
    175.4     0       0  captures<=4
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **3** (largest dimension 341px) at t=22.1s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2340        0        0
       end      16384        3602       76        1
      peak      16384        3602       78        1
```

Entity count rose by 12288 and then held flat at 16384 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **1279** (0 visible), text2d 162, per-view projections 99 at t=87.4s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5541** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         0.212          0.698      170  render/main_transparent_pass_3d/elapsed_gpu
         0.194          0.974      170  render/main_transparent_pass_3d/elapsed_cpu
         0.158          0.306      170  render/clustering/elapsed_gpu
         0.069          0.682      177  render/msaa_writeback/elapsed_gpu
         0.059          0.247      177  render/ui/elapsed_gpu
         0.043          0.168      170  render/main_opaque_pass_3d/elapsed_cpu
         0.038          0.157      170  render/main_opaque_pass_3d/elapsed_gpu
         0.035          0.135      177  render/ui/elapsed_cpu
         0.033          0.135      170  render/clustering/elapsed_cpu
         0.029          0.062      177  render/main_opaque_pass_2d/elapsed_cpu
         0.028          0.067      177  render/upscaling/elapsed_gpu
         0.026          0.072      170  render/early_mesh_preprocessing/elapsed_gpu
         0.012          0.015      170  render/bin_unpacking/elapsed_gpu
         0.008          0.028      177  render/main_opaque_pass_2d/elapsed_gpu
         0.005          0.044      177  render/msaa_writeback/elapsed_cpu
         0.005          0.023      170  render/bin_unpacking/elapsed_cpu
         0.004          0.013      170  render/early_mesh_preprocessing/elapsed_cpu
         0.004          0.028      177  render/main_transparent_pass_2d/elapsed_gpu
         0.003          0.037      177  render/upscaling/elapsed_cpu
         0.001          0.006      177  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   5109789.500   11087002.000      170  render/main_transparent_pass_3d/fragment_shader_invocations
   1391611.141    4100499.000      170  render/main_opaque_pass_3d/fragment_shader_invocations
    521387.576   12112086.000      177  render/ui/fragment_shader_invocations
     80168.678      94116.000      177  render/main_opaque_pass_2d/fragment_shader_invocations
      3915.465       6963.000      170  render/main_transparent_pass_3d/vertex_shader_invocations
      1957.182       3481.000      170  render/main_transparent_pass_3d/clipper_invocations
       882.076       1808.000      170  render/main_transparent_pass_3d/clipper_primitives_out
       679.266       1634.000      177  render/ui/vertex_shader_invocations
       338.633        816.000      177  render/ui/clipper_primitives_out
       338.633        816.000      177  render/ui/clipper_invocations
       207.812        448.000      170  render/early_mesh_preprocessing/compute_shader_invocations
        78.059        774.000      170  render/main_opaque_pass_3d/vertex_shader_invocations
        38.976        386.000      170  render/main_opaque_pass_3d/clipper_invocations
        24.159        116.000      170  render/main_opaque_pass_3d/clipper_primitives_out
         3.960          4.000      177  render/main_opaque_pass_2d/vertex_shader_invocations
         1.960          2.000      177  render/main_opaque_pass_2d/clipper_invocations
         1.960          2.000      177  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      177  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      177  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      177  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      177  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000      170  render/bin_unpacking/compute_shader_invocations
```

- CPU pass timings: **measured** (10 spans).
- GPU pass timings: **measured** (10 spans).
- Pipeline statistics: **measured** (22 diagnostics).

Full series: `render_diagnostics.csv`.

## Bevy systems and zones (Tracy)

UNAVAILABLE — no Tracy capture:

```text
--no-tracy was passed; no per-system or per-render-pass timings were collected
```

Without it there are no per-Bevy-system or per-render-pass zone timings;
`perf` reports native symbols, which cannot be mapped back to a system.

## Which phase of the frame owned the time

Mean milliseconds per frame over 12566 frames, summing to 14.60ms:

```text
    5.17 ms   35.4%  PreUpdate
    4.43 ms   30.4%  Update
    2.55 ms   17.5%  PostUpdate
    1.87 ms   12.8%  outside
    0.31 ms    2.1%  Last
    0.12 ms    0.8%  First
    0.06 ms    0.4%  RunFixedMainLoop
    0.05 ms    0.4%  SpawnScene
    0.03 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    5.17    13.86     2.68   PreUpdate
    4.43     8.21     1.85   Update
    2.55     4.38     1.71   PostUpdate
    1.87     4.27     2.29   outside
    0.31     0.41     1.34   Last
    0.12     0.25     2.12   First
    0.06     0.14     2.15   RunFixedMainLoop
    0.05     0.08     1.48   SpawnScene
    0.03     0.06     1.88   StateTransition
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
  78.8%  game binary + its Rust/C deps
  17.5%  kernel
   3.6%  GPU driver / graphics stack
   0.1%  audio
   0.0%  software rasterizer (CPU emulating a GPU)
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
     1.49%  ambition_game_b  ambition_game_bin                    [.] _RNvXNtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor15single_threadedNtB2_22SingleThreadedExecutorNtB4_14SystemExecutor3run       
     1.35%  ambition_game_b  libc.so.6                            [.] __memcmp_evex_movbe                                                                                                               
     1.24%  Compute Task Po  ambition_game_bin                    [.] _RNvMs1_NtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor14multi_threadedNtB5_7Context13tick_executor                               
     1.19%  ambition_game_b  ambition_game_bin                    [.] _mi_page_malloc_zero                                                                                                              
     1.17%  sprite-sheet-wa  ambition_game_bin                    [.] _RNvMs0_NtCsbvgXtCYhFQM_3ron5parseNtB5_6Parser25next_chars_while_from_len                                                         
     0.89%  Compute Task Po  ambition_game_bin                    [.] _mi_page_malloc_zero                                                                                                              
     0.86%  sprite-sheet-wa  libc.so.6                            [.] __memcmp_evex_movbe                                                                                                               
     0.74%  Compute Task Po  ambition_game_bin                    [.] _RNvMs0_CskcALTNMK4HP_11fixedbitsetNtB5_11FixedBitSet11is_disjoint                                                                
     0.70%  Compute Task Po  libc.so.6                            [.] __memmove_evex_unaligned_erms                                                                                                     
     0.70%  ambition_game_b  libc.so.6                            [.] __memmove_evex_unaligned_erms                                                                                                     
     0.65%  sprite-sheet-wa  ambition_game_bin                    [.] _RNvMs1_NtCsbvgXtCYhFQM_3ron5parseNtB5_6Parser7skip_ws                                                                            
     0.55%  ambition_game_b  [kernel.kallsyms]                    [k] isolate_migratepages_block                                                                                                        
     0.54%  Compute Task Po  ambition_game_bin                    [.] _RNvXs5_NtCs69OBigtrrxB_12futures_lite6futureINtB5_2OrIBH_NCNCNCNCNCNvMs0_NtCsgj6DOFt7Q3u_10bevy_tasks9task_poolNtB19_8TaskPool12n
     0.50%  sprite-sheet-wa  ambition_game_bin                    [.] _RINvMs1_NtCsbvgXtCYhFQM_3ron5parseNtB6_6Parser5floatfECsbIpcjIODLS7_27ambition_sprite_part_format                                
     0.48%  ambition_game_b  ambition_game_bin                    [.] mi_free                                                                                                                           
     0.39%  Compute Task Po  ambition_game_bin                    [.] _mi_page_free_collect                                                                                                             
     0.35%  ambition_game_b  [kernel.kallsyms]                    [k] isolate_freepages_block                                                                                                           
     0.34%  Compute Task Po  ambition_game_bin                    [.] _RNvMNtCshxi8qmjrLJU_16concurrent_queue7boundedINtB2_7BoundedNtNtCs8DjRAIFA6gp_10async_task8runnable8RunnableE3popCsgj6DOFt7Q3u_10
     0.32%  Compute Task Po  [kernel.kallsyms]                    [k] psi_group_change                                                                                                                  
     0.32%  ambition_game_b  ambition_game_bin                    [.] _RNvMs0_NtNtCsc10A0e2eof2_8bevy_ecs5query5stateINtB5_10QueryStateNtNtB9_6entity6EntityINtNtB7_6filter4WithNtNtCseTFWV9XnriB_16bevy
     0.32%  Compute Task Po  [kernel.kallsyms]                    [k] __update_blocked_fair                                                                                                             
     0.30%  Compute Task Po  ambition_game_bin                    [.] _RNvMNtNtNtNtCsh0g7Hz38UNf_3std3sys4sync5mutex5futexNtB2_5Mutex14lock_contended                                                   
     0.30%  ambition_game_b  ambition_game_bin                    [.] _RNvNtNtCsi3aCrLCx4Hk_15ambition_render9rendering19gate_portal_visuals26sync_portal_ring_animation                                
     0.28%  ambition_game_b  ambition_game_bin                    [.] _RINvNtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor28___rust_begin_short_backtrace12readonly_runbEB8_                            
     0.27%  Compute Task Po  ambition_game_bin                    [.] _RNCINvMNtNtCsc10A0e2eof2_8bevy_ecs5query8par_iterINtB5_12QueryParIterTNtNtB9_6entity6EntityRNtNtCsibNVnGni8J3_11bevy_camera10visi
     0.27%  ambition_game_b  ambition_game_bin                    [.] _RNvMs1_NtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor14multi_threadedNtB5_7Context13tick_executor                               
     0.26%  ambition_game_b  [kernel.kallsyms]                    [k] native_queued_spin_lock_slowpath                                                                                                  
     0.26%  ambition_game_b  ambition_game_bin                    [.] _RNCINvMNtNtCsc10A0e2eof2_8bevy_ecs5query8par_iterINtB5_12QueryParIterTNtNtB9_6entity6EntityRNtNtCsibNVnGni8J3_11bevy_camera10visi
     0.26%  Compute Task Po  ambition_game_bin                    [.] _RNvNtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor28___rust_begin_short_backtrace10run_unsafe                                    
     0.25%  Compute Task Po  [kernel.kallsyms]                    [k] futex_wake                                                                                                                        
     0.25%  ambition_game_b  ambition_game_bin                    [.] _RNvXs3_NtNtCs8uuN1nrGffB_4core4hash3sipINtB5_6HasherNtB5_11Sip13RoundsENtB7_6Hasher5writeCsi3aCrLCx4Hk_15ambition_render.llvm.102
     0.25%  Compute Task Po  ambition_game_bin                    [.] _RNvMs0_NtCshxi8qmjrLJU_16concurrent_queue9unboundedINtB5_9UnboundedNtNtCs8DjRAIFA6gp_10async_task8runnable8RunnableE3popCsgj6DOFt
```

## Assets and render resources

- Decoded images: 37 → 1515 (713.7 MP, 2855.0 MB of decode work).
- Images resident at end: 922.
- **Resident image BYTES at end: 2855.0 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 4 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **422 images (243.9 MP)** at 25.8s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 841) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⚠ 95 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **9 of 173 notable decodes landed during SETTLED play** (15.6 MP) — more than 3s after the last room finished loading. Each was decoded during play (observed timing, not a measured stall).

Worst offenders by megapixels:

```text
   4.2MP  at 17.197s  content://ambition_shared/backgrounds/parallax_layers/full/cave_near_background.png
   2.2MP  at 17.158s  content://ambition_shared/backgrounds/parallax_layers/full/cave_foreground.png
   2.0MP  at 17.173s  content://ambition_shared/backgrounds/parallax_layers/full/cave_far_backplate.png
   1.6MP  at 17.023s  content://ambition_shared/backgrounds/parallax_layers/full/eclipse_near_background.png
   1.3MP  at 17.173s  content://ambition_shared/backgrounds/parallax_layers/full/cave_sky.png
   1.3MP  at 22.883s  content://ambition_shared/backgrounds/parallax_layers/full/frontier_planet_sky_sky.png
   1.0MP  at 17.013s  content://ambition_shared/backgrounds/parallax_layers/full/eclipse_foreground.png
   1.0MP  at 17.013s  content://ambition_shared/backgrounds/parallax_layers/full/eclipse_far_backplate.png
   1.0MP  at 17.023s  content://ambition_shared/backgrounds/parallax_layers/full/eclipse_sky.png
```

Textures decoded more than once:

```text
   3x  content://ambition_shared/__art/bundles/2ae5eb54727c54e6477f8e5cf614b7f813ab98cd56ee94f12149bb05dd5afc1b/runtime/full/sprites/full/peyote_lean_parts.png
   3x  content://ambition_shared/__art/bundles/2e89c715e8721d7d15dcb7beeb8d8d15c7ef733e5f3122eaee51628fb0cbf8e9/runtime/full/sprites/full/rocq_parts.png
   3x  content://ambition_shared/__art/bundles/9e504f0fb2cda8fb7f5447bb7e7eab4a50a6169c2c042b4f4e92c0d49824d029/runtime/full/sprites/full/snake_eyes_parts.png
   3x  content://ambition_shared/__art/bundles/11abe316f41acc20c7832599bc4d75c415a150d6f7618fea1b1315a18b535120/runtime/full/sprites/full/sodium_elemental_parts.png
   3x  content://ambition_shared/__art/bundles/1d1d3756d2732b4039d044d5d5fd00f7d48d4c607b3682be9792cba6bc58f07d/runtime/full/sprites/full/bismuth_elemental_spritesheet.png
   3x  content://ambition_shared/__art/bundles/af8c4004d25b0724e07d4cade6505954fffc84e6f85bee47ab06b133c3748ab5/runtime/full/sprites/full/camel_parts.png
   3x  content://ambition_shared/__art/bundles/7d7280d0ef3977a9ec6b33368bbcaa03276e5dde1025d031fcbe5fbd3971be28/runtime/full/sprites/full/earth_elemental_spritesheet.png
   3x  content://ambition_shared/__art/bundles/c52493235bd8e4918e0fc6cbaf2ab6111df8822978e70e591bfbbbd303ea774d/runtime/full/sprites/full/one_armed_bandit_spritesheet.png
   3x  content://ambition_shared/__art/bundles/c7eb59133b33f4cfd8c131ad5cffc5019c122472f54f8b848cbefbd60f46a7eb/runtime/full/sprites/full/salt_elemental_parts.png
   3x  content://ambition_shared/__art/bundles/2e89c715e8721d7d15dcb7beeb8d8d15c7ef733e5f3122eaee51628fb0cbf8e9/runtime/full/sprites/full/rocq_spritesheet.png
   3x  content://ambition_shared/__art/bundles/30c2421da45fc38572ad3d3aac04dada9dbf40f0d41a480a471d9d92a1424312/runtime/full/sprites/full/fire_elemental_spritesheet.png
   3x  content://ambition_shared/__art/bundles/e5937360fdbe82806ede5e390f58ed770b58aa296c8db4f162ce5d2969ce780d/runtime/full/sprites/full/hermit_crab_parts.png
   3x  content://ambition_shared/__art/bundles/772e065e0dabb84c57916031070e7eaf614fe411b5417e3e58ac74324efcbb62/runtime/full/sprites/full/lightning_elemental_spritesheet.png
   3x  content://ambition_shared/__art/bundles/1ea4851411d90ead8600622da9d8c58ee23807e12bac440ed2fa55c511764b06/runtime/full/sprites/full/multi_armed_bandit_spritesheet.png
   2x  content://ambition_shared/__art/bundles/a62b6098f03dd495521c3466f48c2bd4fa5cd3a8f06542cbad481ee92f9f6b96/runtime/full/sprites/full/card_shark_parts.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/frontier_interior_near_background.png
   2x  content://ambition_shared/__art/bundles/b464e8d6d341e7db6d35dc767b65b8ed5bb0932828f1b13312e4cba35720946c/runtime/full/sprites/full/loan_shark_spritesheet.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/frontier_interior_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/frontier_interior_sky.png
```

## Collection status

- `warm-build`: 0
- `perf-record`: 0
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 1947108 bytes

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
| `tracy_summary.md / tracy_zones.csv` | per-Bevy-system and per-render-pass zones | no | no |
| `tracy_zone_windows.csv` | the same zones bucketed into time windows | no | no |
| `tracy.trace` | the raw Tracy trace, for the GUI | no | no |
| `alloc_by_span.csv` | perf_probe: allocations per Bevy system / tracing span | no | no |
| `churn_by_site.csv` | perf_probe: spawns, despawns, inserts, removes per source line | no | no |
| `changes_by_site.csv` | perf_probe: component and resource values marked changed, per source line | no | no |
| `perf_windows/` | one flat perf report per time slice | yes | yes |
| `perf_report.txt` | whole-run flat perf report | yes | yes |
| `perf-report-active.txt` | native symbols restricted to the live-match interval | no | no |
| `perf-report-active-by-dso.txt` | live-match-only shared-object CPU proportions | no | no |
| `perf-report-active-by-thread.txt` | live-match-only thread CPU proportions | no | no |
| `match-window.json` | primary pass live-start/end markers and native filter bounds | no | no |
| `tracy_diagnostic` | second launch: Tracy build, stderr, and diagnostic metadata | no | no |
| `perf-report-by-dso.txt` | which shared object owned the CPU | yes | yes |
| `game-stderr-stamped.txt` | the game's own log, stamped with seconds since launch | yes | yes |
| `perf.data` | the raw perf capture | yes | no |

