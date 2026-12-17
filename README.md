# Prosecco

I’m directing a swarm of AI agents to develop **Prosecco**, an experimental Windows fork of [VODKA](https://github.com/skuza-oss/vodka). My goal is smoother gameplay on a 6 GB GPU without cutting crowds, traffic or visual detail.

[Build history](#build-history) · [Performance](#performance) · [Upstream project](https://github.com/skuza-oss/vodka)

### Current build · V5.2

I test performance in normal play, including driving, exploring on foot, entering buildings and fighting. The agents compare frame times, check memory use and challenge each other’s findings. I use those results to decide what to test next.

**Development updates only.** Prosecco is still in testing. No public build, source package or installer is available from this page. A 6 GB GPU is below upstream’s published minimum.

## Build history

| Build | What changed | Test result |
|:--|:--|:--|
| **V5.2** | A shortcut for single memory mappings, two strategies for fitting allocations into gaps and earlier release of spare memory | 16 switch combinations checked offline. Mixed play with the mapping shortcut on averaged **22.73 raw FPS**. |
| **V5.1** | GPU timing, missing draw counts, texture detail tracking and an optional shorter cleanup search | Four combinations checked offline. No separate gameplay score. |
| **V5** | Moved to VODKA 0.7.7. Adopted adaptive drawing submissions and kept the V4 geometry changes | **26.51 raw FPS** during mixed play at DLSS Quality. |
| **V4** | Smaller 256 KiB geometry blocks, brief reuse of an empty block and shared full-precision positions for ray tracing | **25.48 raw FPS** during mixed play. One busy sample needed about 99 MiB less geometry space. |
| **V3** | Temporary texture lookup and hints for repeated failed memory checks | **24.20 raw FPS** during mixed play. Only six of 3,450 searches used the lookup. |
| **V2** | Smaller draw batches, less repeated setup, reuse of gaps, smaller memory blocks, paced cleanup and texture retention | **18.00 raw FPS** over five minutes downtown. Draw distance and texture settings also changed. |
| **V1** | Added measurements and a timed comparison of texture repacking | **15.15 raw FPS** over 12 minutes downtown. Pausing repacking showed no clear benefit. |
| **Before V1** | Original VRAM patch, profiling, stall detection and scheduling experiments | Restored the original memory patch before V1. No paired stock run. |

## Performance

These are observations from separate sessions. The routes, gameplay and settings varied. The numbers cannot isolate the effect of a single change.

| Mixed play | Scored time | Raw FPS | Estimated FPS with 2× frame generation | Frames below 24 FPS | Slowest 30 seconds |
|:--|--:|--:|--:|--:|--:|
| V5 | 14m 24s | 26.51 | 53.0 | 29.67% | 19.23 FPS |
| V5.2 | 26m 37s | 22.73 | 45.4 | 60.19% | 17.04 FPS |

V5.2 took longer to render frames in the full session. Comparing similar workloads narrowed the gap. The next test keeps the mapping shortcut enabled and switches detailed GPU timing off to check the cost of measurement. Basic performance tracking stays on.

### Next test vote

All 15 AI review roles ranked the same four options. Each ranking gave 3, 2, 1 and 0 points in order. The vote chooses the next experiment only.

| Test | Points out of 45 |
|:--|--:|
| Switch detailed GPU timing off | 45 |
| Isolate the single mapping shortcut | 26 |
| Group graphics work offline | 19 |
| Enable the shorter texture cleanup search | 0 |

## Credits

Prosecco is an independent City Lab project. Credit to skuza and the [VODKA and larp contributors](https://github.com/skuza-oss/vodka#license-and-credits). VODKA is licensed under GPL-3.0-or-later.

