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
- perf.data bytes: 4255567

## Interesting record stderr
- simpleperf I cmd_record.cpp:891] Samples recorded: 9877. Samples lost: 0.

## Top simpleperf report lines
```text
7.46%     Compute Task Po  [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa25316c2e4]
1.49%     android_main     [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa25316c2e4]
1.05%     android_main     /vendor/lib64/hw/vulkan.adreno.so                                                                                         !!!0000!d96d9ec5e29c21949f3f32f251c2b5!4783c89!
0.71%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memmove_aarch64_simd
0.58%     Compute Task Po  /data/app/~~qoUcrftU4EK_htE0XMkTwg==/org.erotemic.ambition.sandbox--wsfSD0pcr_bbJgWWOqknQ==/lib/arm64/libambition_app.so  libambition_app.so[+57ab5e60]
0.48%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memcmp_aarch64
0.46%     Compute Task Po  /data/app/~~qoUcrftU4EK_htE0XMkTwg==/org.erotemic.ambition.sandbox--wsfSD0pcr_bbJgWWOqknQ==/lib/arm64/libambition_app.so  libambition_app.so[+62be1d10]
0.46%     android_main     /data/app/~~qoUcrftU4EK_htE0XMkTwg==/org.erotemic.ambition.sandbox--wsfSD0pcr_bbJgWWOqknQ==/lib/arm64/libambition_app.so  libambition_app.so[+57ab5e60]
0.45%     Compute Task Po  /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memmove_aarch64_simd
0.42%     android_main     [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa2531435f0]
0.37%     android_main     /data/app/~~qoUcrftU4EK_htE0XMkTwg==/org.erotemic.ambition.sandbox--wsfSD0pcr_bbJgWWOqknQ==/lib/arm64/libambition_app.so  libambition_app.so[+5ebb41c8]
0.35%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            memset
0.32%     Compute Task Po  [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa2530eb050]
0.30%     android_main     /data/app/~~qoUcrftU4EK_htE0XMkTwg==/org.erotemic.ambition.sandbox--wsfSD0pcr_bbJgWWOqknQ==/lib/arm64/libambition_app.so  libambition_app.so[+62a30c40]
0.29%     Compute Task Po  /data/app/~~qoUcrftU4EK_htE0XMkTwg==/org.erotemic.ambition.sandbox--wsfSD0pcr_bbJgWWOqknQ==/lib/arm64/libambition_app.so  libambition_app.so[+57ac2370]
0.28%     android_main     /data/app/~~qoUcrftU4EK_htE0XMkTwg==/org.erotemic.ambition.sandbox--wsfSD0pcr_bbJgWWOqknQ==/lib/arm64/libambition_app.so  libambition_app.so[+62be1d10]
0.27%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            scudo::Allocator<scudo::AndroidConfig, &(scudo_malloc_postinit)>::deallocate(void*, scudo::
0.26%     Compute Task Po  [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa25316e324]
0.26%     android_main     /data/app/~~qoUcrftU4EK_htE0XMkTwg==/org.erotemic.ambition.sandbox--wsfSD0pcr_bbJgWWOqknQ==/lib/arm64/libambition_app.so  libambition_app.so[+62a6aacc]
0.25%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            scudo::Allocator<scudo::AndroidConfig, &(scudo_malloc_postinit)>::allocate(unsigned long, s
```

## Frame times (`[frame-census]`, the last 12 windows of 5 s)
```text
[frame-census]  157.250s-162.270s frames=151 p50=33.1ms p95=48.4ms p99=53.2ms max=61.4ms archetypes=2568 (+0) entities=2935 sim_ticks=302
[frame-census]  162.270s-167.289s frames=155 p50=31.6ms p95=45.0ms p99=46.6ms max=47.7ms archetypes=2568 (+0) entities=2925 sim_ticks=301
[frame-census]  167.289s-172.292s frames=155 p50=32.6ms p95=46.6ms p99=49.7ms max=51.3ms archetypes=2568 (+0) entities=2925 sim_ticks=301
[frame-census]  172.292s-177.316s frames=155 p50=32.4ms p95=45.3ms p99=47.6ms max=49.5ms archetypes=2568 (+0) entities=2915 sim_ticks=300
[frame-census]  177.316s-182.340s frames=153 p50=32.1ms p95=45.4ms p99=49.9ms max=52.3ms archetypes=2568 (+0) entities=2935 sim_ticks=302
[frame-census]  182.340s-187.387s frames=150 p50=33.9ms p95=48.7ms p99=51.8ms max=52.7ms archetypes=2568 (+0) entities=2915 sim_ticks=303
[frame-census]  187.387s-192.404s frames=150 p50=32.7ms p95=47.4ms p99=51.2ms max=52.5ms archetypes=2568 (+0) entities=2925 sim_ticks=301
[frame-census]  192.404s-197.431s frames=152 p50=33.0ms p95=45.8ms p99=48.4ms max=49.6ms archetypes=2568 (+0) entities=2945 sim_ticks=302
[frame-census]  197.431s-202.445s frames=154 p50=32.6ms p95=44.8ms p99=46.0ms max=48.7ms archetypes=2568 (+0) entities=2915 sim_ticks=300
[frame-census]  202.445s-207.449s frames=155 p50=31.6ms p95=45.1ms p99=47.3ms max=51.5ms archetypes=2568 (+0) entities=2915 sim_ticks=301
[frame-census]  207.449s-212.450s frames=154 p50=32.0ms p95=45.8ms p99=47.9ms max=48.5ms archetypes=2568 (+0) entities=2925 sim_ticks=300
[frame-census]  212.450s-217.487s frames=155 p50=32.5ms p95=44.9ms p99=48.4ms max=49.6ms archetypes=2568 (+0) entities=2915 sim_ticks=302
```

- hub games: all

## simpleperf stat excerpt
```text
Performance counter statistics:
#             count  event_name         # count / runtime
  115388.221145(ms)  cpu-clock          #
            923,532  context-switches   # 7.947 K/sec
             68,292  page-faults        # 587.701 /sec
Total test time: 60.002987 seconds.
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
/home/joncrall/code/ambition/target/aarch64-linux-android/android-profile/build/ambition_app/3911651e2916e11f/out/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/android-profile/build/ambition_app/61eba655d6eb88b8/out/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/android-profile/build/ambition_app/811a2b7dddfdba81/out/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/android-profile/build/ambition_app/c9bb821ea5f2e85a/out/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/android-profile/build/ambition_app/fa262d1af7d268d1/out/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/android-profile/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/release/build/ambition_app/788f7b5257578e69/out/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/release/build/ambition_app/9c777d1a6351610b/out/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/release/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_android/app/build/intermediates/merged_jni_libs/debug/mergeDebugJniLibFolders/out/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_android/app/build/intermediates/merged_native_libs/debug/mergeDebugNativeLibs/out/lib/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_android/app/build/intermediates/stripped_native_libs/debug/stripDebugDebugSymbols/out/lib/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_android/app/src/main/jniLibs/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/build/intermediates/merged_jni_libs/debug/mergeDebugJniLibFolders/out/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/build/intermediates/merged_native_libs/debug/mergeDebugNativeLibs/out/lib/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/build/intermediates/stripped_native_libs/debug/stripDebugDebugSymbols/out/lib/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/src/main/jniLibs/arm64-v8a/libambition_app.so
```
