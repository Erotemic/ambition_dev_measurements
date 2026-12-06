# Android profile summary

## Status
- profile-build: 0
- simpleperf-record: 0
- adb-pull-perf: 0
- simpleperf-device-callgraph: 0
- simpleperf-device-flat-comm-dso-symbol: 0
- simpleperf-host-callgraph: 127
- simpleperf-host-flat-comm-dso-symbol: 127
- simpleperf-stat: 0
- gfxinfo-after-record: 0
- gfxinfo-framestats-after-record: 0
- perf.data bytes: 3105086

## Interesting record stderr
- simpleperf I cmd_record.cpp:891] Samples recorded: 5322. Samples lost: 0.

## Top simpleperf report lines
```text
4.45%     Compute Task Po  [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa48796c2e4]
1.99%     android_main     /vendor/lib64/hw/vulkan.adreno.so                                                                                         !!!0000!d96d9ec5e29c21949f3f32f251c2b5!4783c89!
1.50%     android_main     [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa48796c2e4]
1.01%     android_main     /data/app/~~9NMQCJ7INNu79VLT2TeiGA==/org.erotemic.ambition.sandbox-6X3K7KYnam23ObPFEclfUQ==/lib/arm64/libambition_app.so  libambition_app.so[+44833304]
1.00%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            memset
0.86%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memcmp_aarch64
0.86%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memmove_aarch64_simd
0.51%     android_main     /vendor/lib64/hw/vulkan.adreno.so                                                                                         !!!0000!097ece140a689b3ba2b5661cb74dce!4783c89!
0.49%     android_main     /vendor/lib64/hw/vulkan.adreno.so                                                                                         !!!0000!bb16f0bc38febaa4b4ae4f72493245!4783c89!
0.47%     Compute Task Po  /data/app/~~9NMQCJ7INNu79VLT2TeiGA==/org.erotemic.ambition.sandbox-6X3K7KYnam23ObPFEclfUQ==/lib/arm64/libambition_app.so  libambition_app.so[+44833304]
0.39%     android_main     /vendor/lib64/hw/vulkan.adreno.so                                                                                         !!!0000!84c95bb772bf7dd08fc240b7dd7f78!4783c89!
0.36%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __aarch64_ldadd4_rel
0.36%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            scudo::Allocator<scudo::AndroidConfig, &(scudo_malloc_postinit)>::allocate(unsigned long, s
0.36%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            scudo::Allocator<scudo::AndroidConfig, &(scudo_malloc_postinit)>::deallocate(void*, scudo::
0.32%     android_main     /vendor/lib64/hw/vulkan.adreno.so                                                                                         !!!0000!940f66b05f2a8911c494435445d321!4783c89!
0.30%     android_main     /data/app/~~9NMQCJ7INNu79VLT2TeiGA==/org.erotemic.ambition.sandbox-6X3K7KYnam23ObPFEclfUQ==/lib/arm64/libambition_app.so  @plt
0.30%     android_main     /data/app/~~9NMQCJ7INNu79VLT2TeiGA==/org.erotemic.ambition.sandbox-6X3K7KYnam23ObPFEclfUQ==/lib/arm64/libambition_app.so  libambition_app.so[+4ee08a30]
0.30%     android_main     [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa4879435f0]
0.28%     Compute Task Po  /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memmove_aarch64_simd
0.26%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            pthread_getspecific
0.26%     android_main     /vendor/lib64/hw/vulkan.adreno.so                                                                                         !!!0000!260addb415166054346467f72a0679!4783c89!
```

## Frame times (`[frame-census]`, the last 12 windows of 5 s)
```text
[frame-census]   25.170s-30.193s frames=101 p50=49.1ms p95=68.0ms p99=78.3ms max=80.3ms archetypes=2256 (+24) entities=7374
[frame-census]   30.193s-35.201s frames=95 p50=53.8ms p95=72.4ms p99=97.9ms max=98.3ms archetypes=2268 (+12) entities=7420
[frame-census]   35.201s-40.248s frames=90 p50=53.2ms p95=85.0ms p99=98.6ms max=249.9ms archetypes=2279 (+11) entities=7351
[frame-census]   40.248s-45.251s frames=99 p50=50.9ms p95=71.9ms p99=84.1ms max=96.4ms archetypes=2319 (+40) entities=7373
[frame-census]   45.251s-50.279s frames=90 p50=56.7ms p95=78.1ms p99=80.2ms max=92.8ms archetypes=2319 (+0) entities=7393
[frame-census]   50.279s-55.310s frames=81 p50=60.3ms p95=78.4ms p99=90.2ms max=99.0ms archetypes=2319 (+0) entities=7349
[frame-census]   55.310s-60.321s frames=78 p50=66.1ms p95=87.2ms p99=88.8ms max=111.8ms archetypes=2328 (+9) entities=7371
[frame-census]   60.321s-65.364s frames=90 p50=56.8ms p95=76.0ms p99=83.3ms max=98.6ms archetypes=2328 (+0) entities=7352
[frame-census]   65.364s-70.394s frames=93 p50=56.3ms p95=75.0ms p99=80.0ms max=96.7ms archetypes=2329 (+1) entities=7371
[frame-census]   70.394s-75.439s frames=98 p50=53.5ms p95=70.3ms p99=76.2ms max=79.1ms archetypes=2329 (+0) entities=7346
[frame-census]   75.439s-80.461s frames=97 p50=52.8ms p95=68.7ms p99=85.4ms max=90.3ms archetypes=2329 (+0) entities=7370
[frame-census]   80.461s-85.511s frames=90 p50=55.5ms p95=77.5ms p99=85.8ms max=111.7ms archetypes=2329 (+0) entities=7450
```

- hub games: all

## simpleperf stat excerpt
```text
Performance counter statistics:
#            count  event_name         # count / runtime
  54190.378650(ms)  cpu-clock          #            
           412,237  context-switches   # 7.557 K/sec
            74,450  page-faults        # 1.365 K/sec
Total test time: 30.014760 seconds.
```

## gfxinfo excerpt
```text
Total frames rendered: 0
Janky frames: 0 (0.00%)
Janky frames (legacy): 0 (0.00%)
50th percentile: 4950ms
90th percentile: 4950ms
95th percentile: 4950ms
99th percentile: 4950ms
Number Missed Vsync: 0
HISTOGRAM: 5ms=0 6ms=0 7ms=0 8ms=0 9ms=0 10ms=0 11ms=0 12ms=0 13ms=0 14ms=0 15ms=0 16ms=0 17ms=0 18ms=0 19ms=0 20ms=0 21ms=0 22ms=0 23ms=0 24ms=0 25ms=0 26ms=0 27ms=0 28ms=0 29ms=0 30ms=0 31ms=0 32ms=0 34ms=0 36ms=0 38ms=0 40ms=0 42ms=0 44ms=0 46ms=0 48ms=0 53ms=0 57ms=0 61ms=0 65ms=0 69ms=0 73ms=0 77ms=0 81ms=0 85ms=0 89ms=0 93ms=0 97ms=0 101ms=0 105ms=0 109ms=0 113ms=0 117ms=0 121ms=0 125ms=0 129ms=0 133ms=0 150ms=0 200ms=0 250ms=0 300ms=0 350ms=0 400ms=0 450ms=0 500ms=0 550ms=0 600ms=0 650ms=0 700ms=0 750ms=0 800ms=0 850ms=0 900ms=0 950ms=0 1000ms=0 1050ms=0 1100ms=0 1150ms=0 1200ms=0 1250ms=0 1300ms=0 1350ms=0 1400ms=0 1450ms=0 1500ms=0 1550ms=0 1600ms=0 1650ms=0 1700ms=0 1750ms=0 1800ms=0 1850ms=0 1900ms=0 1950ms=0 2000ms=0 2050ms=0 2100ms=0 2150ms=0 2200ms=0 2250ms=0 2300ms=0 2350ms=0 2400ms=0 2450ms=0 2500ms=0 2550ms=0 2600ms=0 2650ms=0 2700ms=0 2750ms=0 2800ms=0 2850ms=0 2900ms=0 2950ms=0 3000ms=0 3050ms=0 3100ms=0 3150ms=0 3200ms=0 3250ms=0 3300ms=0 3350ms=0 3400ms=0 3450ms=0 3500ms=0 3550ms=0 3600ms=0 3650ms=0 3700ms=0 3750ms=0 3800ms=0 3850ms=0 3900ms=0 3950ms=0 4000ms=0 4050ms=0 4100ms=0 4150ms=0 4200ms=0 4250ms=0 4300ms=0 4350ms=0 4400ms=0 4450ms=0 4500ms=0 4550ms=0 4600ms=0 4650ms=0 4700ms=0 4750ms=0 4800ms=0 4850ms=0 4900ms=0 4950ms=0
GPU HISTOGRAM: 1ms=0 2ms=0 3ms=0 4ms=0 5ms=0 6ms=0 7ms=0 8ms=0 9ms=0 10ms=0 11ms=0 12ms=0 13ms=0 14ms=0 15ms=0 16ms=0 17ms=0 18ms=0 19ms=0 20ms=0 21ms=0 22ms=0 23ms=0 24ms=0 25ms=0 4950ms=0
```

## Symbol candidates
```text
# libambition_app.so candidates
/home/joncrall/code/ambition/target/aarch64-linux-android/android-profile/build/ambition_app/811a2b7dddfdba81/out/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/android-profile/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/release/build/ambition_app/788f7b5257578e69/out/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/release/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/build/intermediates/merged_jni_libs/debug/mergeDebugJniLibFolders/out/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/build/intermediates/merged_native_libs/debug/mergeDebugNativeLibs/out/lib/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/build/intermediates/stripped_native_libs/debug/stripDebugDebugSymbols/out/lib/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/src/main/jniLibs/arm64-v8a/libambition_app.so
```
