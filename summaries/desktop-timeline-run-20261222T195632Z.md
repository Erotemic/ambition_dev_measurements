# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `7271e6504686` on `main` |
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

Observed span of the game's own log: **53.4s**.

## Frame time

34 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     11.7      58    43.5     8.2    66.2   136.8   1644.8
      9.2      89    20.3     8.1    17.4    70.6    920.7
     12.7      42    22.5    11.3    58.3   258.6    258.6
      5.4       1   193.9   193.9   193.9   193.9    193.9
      6.4      82    11.2     8.3    15.3    38.8    167.7
     14.7      85    11.9    10.9    19.7    28.4     35.2
     31.8      98    10.3     9.9    14.3    18.9     27.5
     27.7      83    12.1    11.2    22.4    25.2     27.2
```

Full series: `frame_times.csv`.

18 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   22.816s    1644.8 ms
   20.342s     920.7 ms
   23.231s     258.6 ms
   16.635s     193.9 ms
   16.801s     167.7 ms
   20.513s     136.8 ms
   21.172s     129.4 ms
   22.972s      89.9 ms
   19.051s      70.6 ms
   22.884s      66.2 ms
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
    1     2034     True  central_hub_complex -> hobford_lower_meadow
    2        0     True  hobford_lower_meadow -> intro_hobford
    3        0     True  intro_hobford -> hobford_town_office
    4        0     True  hobford_town_office -> intro_hobford
    5        0     True  intro_hobford -> hobford_downtown
    6        0     True  hobford_downtown -> intro_millstream
```

Frames over 33.4 ms AFTER the last transition was logged (t=46.677s): **1**, worst 34.6 ms.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 2289 images / 321.2 MP in total; 61 were notable enough to print.

```text
ordered by: frame
before central_hub_complex: 21 image(s), 78.8 MP
  character-sheet          5    41.8 MP
  unknown                  6    11.0 MP
  parallax                 4     9.7 MP
  fx-sheet                 3     6.6 MP
  character-parts          1     5.1 MP
  vanity-card              2     4.6 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      4.3        5       3      1       0      1
      5.4        5       3      1       0      1
      6.4        5       3      1       0      1
      7.4        5       3      1       0      1
      9.2        5       3      1       0      1
     11.7        7       4      1       1      1
     12.7        6       3      1       0      1
     13.7        6       3      1       0      1
     14.7        6       3      1       0      1
     15.7        6       3      1       0      1
     16.7        6       3      1       0      1
     17.7        6       3      1       0      1
     18.7        6       3      1       0      1
     19.7        6       3      1       0      1
     20.7        6       3      1       0      1
     21.7        6       3      1       0      1
     22.7        6       3      1       0      1
     23.7        8       5      1       2      1
     24.7        6       3      1       0      1
     25.7        6       3      1       0      1
     26.7        6       3      1       0      1
     27.7        6       3      1       0      1
     28.8        8       5      1       2      1
     29.8        6       3      1       0      1
     30.8        6       3      1       0      1
     31.8        6       3      1       0      1
     32.8        6       3      1       0      1
     33.8        6       3      1       0      1
     34.8        6       3      1       0      1
     35.8        6       3      1       0      1
     36.8        6       3      1       0      1
     37.8        6       3      1       0      1
     38.8        6       3      1       0      1
     39.8        6       3      1       0      1
     40.8        6       3      1       0      1
```

Peak world-rendering cameras: **1** at t=4.3s.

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

Peak active portal capture rigs: **0** of 0 at t=4.3s.

```text
        t  rigs  active  budget
      4.3     0       0  captures<=2
      6.4     0       0  captures<=4
      9.2     0       0  captures<=4
     12.7     0       0  captures<=4
     14.7     0       0  captures<=4
     16.7     0       0  captures<=4
     18.7     0       0  captures<=4
     20.7     0       0  captures<=4
     22.7     0       0  captures<=4
     24.7     0       0  captures<=4
     26.7     0       0  captures<=4
     28.8     0       0  captures<=4
     30.8     0       0  captures<=4
     32.8     0       0  captures<=4
     34.8     0       0  captures<=4
     36.8     0       0  captures<=4
     38.8     0       0  captures<=4
     40.8     0       0  captures<=4
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **2** (largest dimension 288px) at t=23.7s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2303        0        0
       end       4096        3195        5        1
      peak       4096        3195       18        1
```

Peak sprites: **123** (24 visible), text2d 39, per-view projections 24 at t=23.7s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5393** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         0.170          0.439       29  render/main_transparent_pass_3d/elapsed_gpu
         0.147          0.249       29  render/main_transparent_pass_3d/elapsed_cpu
         0.122          0.159       29  render/clustering/elapsed_gpu
         0.046          0.234       33  render/ui/elapsed_gpu
         0.040          0.056       33  render/msaa_writeback/elapsed_gpu
         0.032          0.062       29  render/main_opaque_pass_3d/elapsed_gpu
         0.030          0.060       29  render/main_opaque_pass_3d/elapsed_cpu
         0.028          0.044       33  render/ui/elapsed_cpu
         0.025          0.051       29  render/clustering/elapsed_cpu
         0.025          0.033       33  render/main_opaque_pass_2d/elapsed_cpu
         0.020          0.023       29  render/early_mesh_preprocessing/elapsed_gpu
         0.019          0.030       33  render/upscaling/elapsed_gpu
         0.015          0.030       33  render/main_opaque_pass_2d/elapsed_gpu
         0.011          0.012       29  render/bin_unpacking/elapsed_gpu
         0.004          0.013       29  render/bin_unpacking/elapsed_cpu
         0.004          0.004       33  render/main_transparent_pass_2d/elapsed_gpu
         0.003          0.006       33  render/msaa_writeback/elapsed_cpu
         0.003          0.010       29  render/early_mesh_preprocessing/elapsed_cpu
         0.002          0.004       33  render/upscaling/elapsed_cpu
         0.001          0.002       33  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   6064984.276   11224763.000       29  render/main_transparent_pass_3d/fragment_shader_invocations
   2480861.241    4613069.000       29  render/main_opaque_pass_3d/fragment_shader_invocations
   1093716.576   13265134.000       33  render/ui/fragment_shader_invocations
     76614.182      94116.000       33  render/main_opaque_pass_2d/fragment_shader_invocations
      1926.000       3019.000       29  render/main_transparent_pass_3d/vertex_shader_invocations
       962.621       1509.000       29  render/main_transparent_pass_3d/clipper_invocations
       743.103       1198.000       29  render/main_transparent_pass_3d/clipper_primitives_out
       613.515       1102.000       33  render/ui/vertex_shader_invocations
       305.758        550.000       33  render/ui/clipper_primitives_out
       305.758        550.000       33  render/ui/clipper_invocations
       207.448        320.000       29  render/early_mesh_preprocessing/compute_shader_invocations
        63.862        164.000       29  render/main_opaque_pass_3d/vertex_shader_invocations
        31.931         82.000       29  render/main_opaque_pass_3d/clipper_invocations
        25.172         62.000       29  render/main_opaque_pass_3d/clipper_primitives_out
         3.879          4.000       33  render/main_opaque_pass_2d/vertex_shader_invocations
         1.879          2.000       33  render/main_opaque_pass_2d/clipper_invocations
         1.879          2.000       33  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000       33  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000       33  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000       33  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000       33  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000       29  render/bin_unpacking/compute_shader_invocations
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

Mean milliseconds per frame over 3591 frames, summing to 10.17ms:

```text
    3.33 ms   32.8%  Update
    2.63 ms   25.9%  PreUpdate
    2.06 ms   20.2%  outside
    1.72 ms   16.9%  PostUpdate
    0.20 ms    2.0%  Last
    0.10 ms    0.9%  First
    0.05 ms    0.5%  RunFixedMainLoop
    0.05 ms    0.4%  SpawnScene
    0.02 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    3.33     7.43     2.23   Update
    2.63     7.70     2.92   PreUpdate
    2.06     4.27     2.08   outside
    1.72     3.23     1.88   PostUpdate
    0.20     0.27     1.34   Last
    0.10     0.20     2.07   First
    0.05     0.12     2.38   RunFixedMainLoop
    0.05     0.07     1.56   SpawnScene
    0.02     0.05     1.96   StateTransition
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
  99.8%  the game itself
   0.2%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 99.8%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  68.0%  game binary + its Rust/C deps
  28.2%  kernel
   3.8%  GPU driver / graphics stack
   0.0%  audio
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
     1.54%  ambition_game_b  [kernel.kallsyms]                [k] native_queued_spin_lock_slowpath                                                                                                      
     1.31%  ambition_game_b  ambition_game_bin                [.] _RNvXNtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor15single_threadedNtB2_22SingleThreadedExecutorNtB4_14SystemExecutor3run           
     1.29%  ambition_game_b  libc.so.6                        [.] __memcmp_evex_movbe                                                                                                                   
     1.25%  ambition_game_b  ambition_game_bin                [.] _mi_page_malloc_zero                                                                                                                  
     1.22%  Compute Task Po  ambition_game_bin                [.] _RNvMs1_NtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor14multi_threadedNtB5_7Context13tick_executor                                   
     1.17%  ambition_game_b  [kernel.kallsyms]                [k] isolate_freepages_block                                                                                                               
     1.08%  ambition_game_b  [kernel.kallsyms]                [k] isolate_migratepages_block                                                                                                            
     1.01%  ambition_game_b  [kernel.kallsyms]                [k] copy_page                                                                                                                             
     0.81%  ambition_game_b  [kernel.kallsyms]                [k] clear_page_erms                                                                                                                       
     0.78%  Compute Task Po  libc.so.6                        [.] __memmove_evex_unaligned_erms                                                                                                         
     0.77%  Compute Task Po  ambition_game_bin                [.] _RNvMs0_CskcALTNMK4HP_11fixedbitsetNtB5_11FixedBitSet11is_disjoint                                                                    
     0.75%  ambition_game_b  libc.so.6                        [.] __memmove_evex_unaligned_erms                                                                                                         
     0.65%  ambition_game_b  [kernel.kallsyms]                [k] __reset_isolation_pfn                                                                                                                 
     0.55%  ambition_game_b  ambition_game_bin                [.] _RNvMs0_NtCsbvgXtCYhFQM_3ron5parseNtB5_6Parser25next_chars_while_from_len                                                             
     0.51%  Compute Task Po  ambition_game_bin                [.] _mi_page_malloc_zero                                                                                                                  
     0.49%  Compute Task Po  ambition_game_bin                [.] _RNvXs5_NtCs69OBigtrrxB_12futures_lite6futureINtB5_2OrIBH_NCNCNCNCNCNvMs0_NtCsgj6DOFt7Q3u_10bevy_tasks9task_poolNtB19_8TaskPool12new_i
     0.47%  ambition_game_b  ambition_game_bin                [.] blake3_hash_many_avx512                                                                                                               
     0.46%  ambition_game_b  ambition_game_bin                [.] _RNvMs0_NtNtCsc10A0e2eof2_8bevy_ecs5query5stateINtB5_10QueryStateNtNtB9_6entity6EntityINtNtB7_6filter4WithNtNtCs4n0Xb124RL0_35ambition
     0.43%  ambition_game_b  ambition_game_bin                [.] _RNvMs0_NtNtCsc10A0e2eof2_8bevy_ecs5query5stateINtB5_10QueryStateNtNtB9_6entity6EntityINtNtB7_6filter4WithNtNtCseWwo4aLrumA_23ambition
     0.41%  ambition_game_b  [kernel.kallsyms]                [k] xas_descend                                                                                                                           
     0.37%  Compute Task Po  ambition_game_bin                [.] _RNvMNtCshxi8qmjrLJU_16concurrent_queue7boundedINtB2_7BoundedNtNtCs8DjRAIFA6gp_10async_task8runnable8RunnableE3popCsgj6DOFt7Q3u_10bevy
     0.35%  Compute Task Po  ambition_game_bin                [.] _mi_page_free_collect                                                                                                                 
     0.35%  ambition_game_b  ambition_game_bin                [.] _RNvMs1_NtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor14multi_threadedNtB5_7Context13tick_executor                                   
     0.34%  IO Task Pool (1  ambition_game_bin                [.] _RNvMs_NtCs7XWftHES68M_8fdeflate10decompressNtB4_12Decompressor4read                                                                  
     0.33%  ambition_game_b  ambition_game_bin                [.] _RNvMs1_NtCsbvgXtCYhFQM_3ron5parseNtB5_6Parser7skip_ws                                                                                
     0.33%  ambition_game_b  ambition_game_bin                [.] mi_free                                                                                                                               
     0.32%  ambition_game_b  [kernel.kallsyms]                [k] _copy_to_iter                                                                                                                         
     0.28%  ambition_game_b  ambition_game_bin                [.] _RNvMs0_NtNtCsc10A0e2eof2_8bevy_ecs5query5stateINtB5_10QueryStateNtNtB9_6entity6EntityINtNtB7_6filter4WithNtNtCseTFWV9XnriB_16bevy_yar
     0.28%  ambition_game_b  [kernel.kallsyms]                [k] __buffer_migrate_folio                                                                                                                
     0.27%  Compute Task Po  ambition_game_bin                [.] _RNvNtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor28___rust_begin_short_backtrace10run_unsafe                                        
     0.27%  ambition_game_b  [kernel.kallsyms]                [k] __free_one_page                                                                                                                       
     0.26%  ambition_game_b  ambition_game_bin                [.] _RINvNtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor28___rust_begin_short_backtrace12readonly_runbEB8_                                
     0.25%  Compute Task Po  [kernel.kallsyms]                [k] try_to_wake_up                                                                                                                        
```

## Assets and render resources

- Decoded images: 49 → 2289 (321.2 MP, 1285.0 MB of decode work).
- Images resident at end: 2063.
- **Resident image BYTES at end: 1285.0 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 4 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **1882 images (189.8 MP)** at 17.6s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 337) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⚠ 5 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **7 of 61 notable decodes landed during SETTLED play** (8.2 MP) — more than 3s after the last room finished loading. Each was decoded during play (observed timing, not a measured stall).

Worst offenders by megapixels:

```text
   1.6MP  at 19.515s  content://ambition_shared/backgrounds/parallax_layers/full/creator_workshop_near_background.png
   1.6MP  at 21.289s  content://ambition_shared/backgrounds/parallax_layers/full/cave_near_background.png
   1.0MP  at 19.515s  content://ambition_shared/backgrounds/parallax_layers/full/creator_workshop_sky.png
   1.0MP  at 19.515s  content://ambition_shared/backgrounds/parallax_layers/full/creator_workshop_far_backplate.png
   1.0MP  at 21.279s  content://ambition_shared/backgrounds/parallax_layers/full/cave_sky.png
   1.0MP  at 21.279s  content://ambition_shared/backgrounds/parallax_layers/full/cave_foreground.png
   1.0MP  at 21.288s  content://ambition_shared/backgrounds/parallax_layers/full/cave_far_backplate.png
```

Textures decoded more than once:

```text
   2x  content://ambition_shared/backgrounds/parallax_layers/full/cave_sky.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/cave_foreground.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/cave_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/cave_near_background.png
```

## Collection status

- `warm-build`: 0
- `perf-record`: 0
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 544436 bytes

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

