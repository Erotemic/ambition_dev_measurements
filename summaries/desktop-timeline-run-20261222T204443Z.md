# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `f456820183ef` on `main` |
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

Observed span of the game's own log: **133.8s**.

## Frame time

123 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     18.7      45    46.3     8.9    22.2  1631.8   1631.8
     21.5      11   167.1     7.1  1563.5  1563.5   1563.5
     87.1      83    14.5    11.1    23.1    36.2    230.1
     22.5      79    12.2     7.5    25.7    87.4    211.1
     23.5     102     9.8     7.7    12.3    25.5    172.7
      2.6       2    97.7   106.8   106.8   106.8    106.8
    100.2      75    13.3    10.8    33.8    49.1     96.3
     88.1      61    16.1    12.8    30.4    71.8     89.5
```

Full series: `frame_times.csv`.

60 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   23.995s    1631.8 ms
   26.789s    1563.5 ms
   92.393s     230.0 ms
   27.141s     211.1 ms
   28.583s     172.7 ms
    7.880s     106.8 ms
   25.139s      97.8 ms
   92.872s      89.5 ms
    7.774s      88.5 ms
   26.930s      87.4 ms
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
    2        0     True  central_hub_complex -> hall_of_bosses
    3        0     True  hall_of_bosses -> gnu_ton_approach
    4        0     True  gnu_ton_approach -> gnu_ton_arena
```

Frames over 33.4 ms AFTER the last transition was logged (t=37.663s): **47**, worst 230.0 ms.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

⛔ **THE SPIKE LOG HIT ITS 60-LINE CAP, so this count is a FLOOR, not a total.** Percentile summaries continued; the per-frame lines did not.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 2771 images / 623.0 MP in total; 193 were notable enough to print.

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
      1.4        5       3      1       0      1
      7.6        5       3      1       0      1
     13.6        5       3      1       0      1
     21.5        7       4      1       1      1
     27.5        6       3      1       0      1
     33.5        6       3      1       0      1
     39.6       24       8      2       5      1
     45.6       16       4      1       1      1
     51.6       25       6      1       3      1
     57.7       23      14      2      11      1
     63.7       21       8      1       5      1
     69.8        8       3      1       0      1
     75.8       20       7      3       4      1
     81.9       16       6      1       3      1
     88.1        8       3      1       0      1
     94.1       25       4      2       1      1
    100.2        8       3      1       0      1
    106.2       32       9      2       6      1
    112.3        8       3      1       0      1
    118.3        8       3      1       0      1
    124.4        8       3      1       0      1
```

Peak world-rendering cameras: **4** at t=76.8s.

⭐ **The world was drawn 4 times in one frame at peak.** Only
cameras that draw the SIMULATED WORLD are counted — main gameplay, a
split-screen local view, a portal capture rig — so the HUD is not one of
these. Each is a full pass over the visible population. Check
`camera_views.csv` for which roles were live together and at what
resolution each drew.

Distinct cameras seen, by role:

```text
             hud  Front HUD Camera
      local_view  Card view camera, Main Camera
       offscreen  Portal carry camera 0, Portal carry camera 1, Portal carry camera 10, Portal carry camera 11, Portal
           other  Cube pause camera, Cube scrim display camera, Developer Panel Camera
  portal_capture  Portal view capture (c128), Portal view capture (c129), Portal view capture (c130), Portal view capt
```

Per-sample rows: `camera_views.csv`.

## Portal and offscreen workload

Peak active portal capture rigs: **3** of 4 at t=76.8s.

```text
        t  rigs  active  budget
      1.4     0       0  captures<=2
     11.6     0       0  captures<=4
     23.5     0       0  captures<=4
     33.5     0       0  captures<=4
     43.6     2       1  captures<=4
     53.6     2       0  captures<=4
     63.7     4       0  captures<=4
     73.8     2       0  captures<=4
     83.9     2       0  captures<=4
     94.1     4       1  captures<=4
    104.2     2       0  captures<=4
    114.3     0       0  captures<=4
    124.4     0       0  captures<=4
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **36** (largest dimension 2048px) at t=64.7s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2303        0        0
       end       8192        4039       37        1
      peak       8192        4039       38        1
```

Entity count rose by 4096 and then held flat at 8192 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **589** (79 visible), text2d 15, per-view projections 42 at t=64.7s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5393** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         0.277          0.623      105  render/main_transparent_pass_3d/elapsed_gpu
         0.134          0.431      105  render/main_transparent_pass_3d/elapsed_cpu
         0.112          0.163      105  render/clustering/elapsed_gpu
         0.054          0.336      122  render/ui/elapsed_gpu
         0.048          1.076      122  render/msaa_writeback/elapsed_gpu
         0.028          0.072      122  render/ui/elapsed_cpu
         0.022          0.313      105  render/early_mesh_preprocessing/elapsed_gpu
         0.022          0.079      105  render/clustering/elapsed_cpu
         0.018          0.042      122  render/upscaling/elapsed_gpu
         0.017          0.056      122  render/main_opaque_pass_2d/elapsed_cpu
         0.014          0.294      105  render/bin_unpacking/elapsed_gpu
         0.009          0.020      122  render/main_opaque_pass_2d/elapsed_gpu
         0.004          0.025      122  render/main_transparent_pass_2d/elapsed_gpu
         0.003          0.006      105  render/main_opaque_pass_3d/elapsed_gpu
         0.003          0.013      105  render/bin_unpacking/elapsed_cpu
         0.003          0.011      122  render/msaa_writeback/elapsed_cpu
         0.002          0.010      105  render/early_mesh_preprocessing/elapsed_cpu
         0.002          0.013      122  render/upscaling/elapsed_cpu
         0.002          0.008      105  render/main_opaque_pass_3d/elapsed_cpu
         0.001          0.015      122  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   9240350.962   12112982.000      105  render/main_transparent_pass_3d/fragment_shader_invocations
   1160708.410   13265218.000      122  render/ui/fragment_shader_invocations
    622263.148    1327104.000      122  render/main_opaque_pass_2d/fragment_shader_invocations
      1909.800       5274.000      105  render/main_transparent_pass_3d/vertex_shader_invocations
       953.952       2634.000      105  render/main_transparent_pass_3d/clipper_invocations
       767.400       2374.000      105  render/main_transparent_pass_3d/clipper_primitives_out
       639.148       1122.000      122  render/ui/vertex_shader_invocations
       318.574        560.000      122  render/ui/clipper_primitives_out
       318.574        560.000      122  render/ui/clipper_invocations
       165.181        384.000      105  render/early_mesh_preprocessing/compute_shader_invocations
         3.861          4.000      122  render/main_opaque_pass_2d/vertex_shader_invocations
         1.861          2.000      122  render/main_opaque_pass_2d/clipper_invocations
         1.861          2.000      122  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      122  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      122  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      122  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      122  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000      105  render/main_opaque_pass_3d/clipper_invocations
         0.000          0.000      105  render/main_opaque_pass_3d/fragment_shader_invocations
         0.000          0.000      105  render/main_opaque_pass_3d/vertex_shader_invocations
         0.000          0.000      105  render/main_opaque_pass_3d/clipper_primitives_out
         0.000          0.000      105  render/bin_unpacking/compute_shader_invocations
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

Mean milliseconds per frame over 12047 frames, summing to 10.46ms:

```text
    3.75 ms   35.9%  Update
    2.87 ms   27.4%  PreUpdate
    1.79 ms   17.1%  PostUpdate
    1.64 ms   15.7%  outside
    0.20 ms    1.9%  Last
    0.10 ms    1.0%  First
    0.05 ms    0.4%  RunFixedMainLoop
    0.04 ms    0.4%  SpawnScene
    0.02 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    3.75     7.39     1.97   Update
    2.87     7.97     2.78   PreUpdate
    1.79     3.26     1.82   PostUpdate
    1.64     3.67     2.24   outside
    0.20     0.24     1.22   Last
    0.10     0.20     1.98   First
    0.05     0.11     2.30   RunFixedMainLoop
    0.04     0.06     1.44   SpawnScene
    0.02     0.04     1.95   StateTransition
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
  99.7%  the game itself
   0.3%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 99.7%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  74.9%  game binary + its Rust/C deps
  20.5%  kernel
   4.5%  GPU driver / graphics stack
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
     2.58%  ambition_game_b  ambition_game_bin                 [.] _mi_page_malloc_zero                                                                                                                 
     1.45%  ambition_game_b  ambition_game_bin                 [.] _RNvXNtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor15single_threadedNtB2_22SingleThreadedExecutorNtB4_14SystemExecutor3run          
     1.40%  Compute Task Po  ambition_game_bin                 [.] _RNvMs1_NtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor14multi_threadedNtB5_7Context13tick_executor                                  
     1.02%  ambition_game_b  libc.so.6                         [.] __memmove_evex_unaligned_erms                                                                                                        
     0.98%  Compute Task Po  ambition_game_bin                 [.] _mi_page_malloc_zero                                                                                                                 
     0.96%  ambition_game_b  libc.so.6                         [.] __memcmp_evex_movbe                                                                                                                  
     0.88%  ambition_game_b  [kernel.kallsyms]                 [k] native_queued_spin_lock_slowpath                                                                                                     
     0.87%  Compute Task Po  ambition_game_bin                 [.] _RNvMs0_CskcALTNMK4HP_11fixedbitsetNtB5_11FixedBitSet11is_disjoint                                                                   
     0.86%  ambition_game_b  ambition_game_bin                 [.] _RNvMsz_NtNtNtCs3BN1jqgSbDf_5alloc11collections5btree3mapINtB5_8IntoIterNtNtCsc10A0e2eof2_8bevy_ecs6entity6EntityTRNtNtNtCsfTQVCIBowy
     0.81%  Compute Task Po  libc.so.6                         [.] __memmove_evex_unaligned_erms                                                                                                        
     0.68%  ambition_game_b  ambition_game_bin                 [.] mi_free                                                                                                                              
     0.66%  Compute Task Po  ambition_game_bin                 [.] _RNvXs5_NtCs69OBigtrrxB_12futures_lite6futureINtB5_2OrIBH_NCNCNCNCNCNvMs0_NtCsgj6DOFt7Q3u_10bevy_tasks9task_poolNtB19_8TaskPool12new_
     0.54%  ambition_game_b  [kernel.kallsyms]                 [k] isolate_migratepages_block                                                                                                           
     0.52%  Compute Task Po  ambition_game_bin                 [.] _mi_page_free_collect                                                                                                                
     0.51%  Compute Task Po  ambition_game_bin                 [.] _RNvNtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor28___rust_begin_short_backtrace10run_unsafe                                       
     0.43%  Compute Task Po  ambition_game_bin                 [.] _RNvMNtCshxi8qmjrLJU_16concurrent_queue7boundedINtB2_7BoundedNtNtCs8DjRAIFA6gp_10async_task8runnable8RunnableE3popCsgj6DOFt7Q3u_10bev
     0.43%  ambition_game_b  [kernel.kallsyms]                 [k] copy_page                                                                                                                            
     0.43%  ambition_game_b  ambition_game_bin                 [.] _RNvMs0_NtNtCsc10A0e2eof2_8bevy_ecs5query5stateINtB5_10QueryStateTNtNtB9_6entity6EntityRNtNtCs4n0Xb124RL0_35ambition_platformer2d_sha
     0.40%  ambition_game_b  ambition_game_bin                 [.] _RINvNtCs8uuN1nrGffB_4core3ptr9drop_glueNtCsasvXAHb3FRI_21ambition_sprite_sheet8SheetRowECsfTQVCIBowyR_15ambition_render.llvm.8343130
     0.40%  Compute Task Po  ambition_game_bin                 [.] _RNvMNtNtNtNtCsh0g7Hz38UNf_3std3sys4sync5mutex5futexNtB2_5Mutex14lock_contended                                                      
     0.37%  Compute Task Po  ambition_game_bin                 [.] _RNvMs0_NtCshxi8qmjrLJU_16concurrent_queue9unboundedINtB5_9UnboundedNtNtCs8DjRAIFA6gp_10async_task8runnable8RunnableE3popCsgj6DOFt7Q3
     0.37%  ambition_game_b  ambition_game_bin                 [.] _RNvMs0_NtNtCsc10A0e2eof2_8bevy_ecs5query5stateINtB5_10QueryStateNtNtB9_6entity6EntityINtNtB7_6filter4WithNtNtCseTFWV9XnriB_16bevy_ya
     0.36%  ambition_game_b  ambition_game_bin                 [.] _RNvMs0_NtNtCsc10A0e2eof2_8bevy_ecs5query5stateINtB5_10QueryStateNtNtB9_6entity6EntityINtNtB7_6filter4WithNtNtCseWwo4aLrumA_23ambitio
     0.35%  ambition_game_b  [kernel.kallsyms]                 [k] isolate_freepages_block                                                                                                              
     0.35%  Compute Task Po  ambition_game_bin                 [.] _RNvMsd_Cs58u4pkT0KQ9_14async_executorNtB5_6Ticker5sleep                                                                             
     0.33%  ambition_game_b  ambition_game_bin                 [.] _RINvNvXs0_NtNtNtCs3BN1jqgSbDf_5alloc11collections5btree3mapINtB8_8BTreeMappppENtNtCs8uuN1nrGffB_4core5clone5Clone5clone13clone_subtr
     0.32%  Compute Task Po  [kernel.kallsyms]                 [k] futex_wake                                                                                                                           
     0.29%  Compute Task Po  libc.so.6                         [.] __memset_evex_unaligned_erms                                                                                                         
     0.29%  ambition_game_b  ambition_game_bin                 [.] _RINvNtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor28___rust_begin_short_backtrace12readonly_runbEB8_                               
     0.29%  Compute Task Po  ambition_game_bin                 [.] _RNvXs0_NtNtCs1LAkwx5UAkG_13gpu_allocator9allocator19free_list_allocatorNtB5_17FreeListAllocatorNtB7_12SubAllocator8allocate         
     0.27%  Compute Task Po  [kernel.kallsyms]                 [k] try_to_wake_up                                                                                                                       
     0.27%  Compute Task Po  [kernel.kallsyms]                 [k] psi_group_change                                                                                                                     
     0.27%  ambition_game_b  [kernel.kallsyms]                 [k] clear_page_erms                                                                                                                      
     0.26%  ambition_game_b  [kernel.kallsyms]                 [k] xas_descend                                                                                                                          
```

## Assets and render resources

- Decoded images: 33 → 2783 (623.2 MP, 2492.7 MB of decode work).
- Images resident at end: 1945.
- **Resident image BYTES at end: 2491.9 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 560 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **1795 images (187.9 MP)** at 25.0s. Each is extracted into the render world once, so this is what a frame spike is made of.

⚠ 120 GENERATED image(s) were allocated during gameplay (202.4 MP) — atlases or render targets, not content. Real cost, but nothing to demand earlier.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 2349) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⚠ 28 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

✔ No notable texture decoded while gameplay was live.

Textures decoded more than once:

```text
 121x  <runtime-generated>
```

## Collection status

- `warm-build`: 0
- `perf-record`: 0
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 1296096 bytes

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

