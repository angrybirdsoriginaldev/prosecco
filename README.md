# Prosecco

I’m directing a swarm of AI agents to develop **Prosecco**, an experimental Windows fork of [VODKA](https://github.com/skuza-oss/vodka). My goal is smoother gameplay on a 6 GB GPU without cutting crowds, traffic or visual detail.

[Build history](#build-history) · [Performance](#performance) · [Upstream project](https://github.com/skuza-oss/vodka)

### Current build · V5.2

I test performance in normal play, including driving, exploring on foot, entering buildings and fighting. The agents compare frame times, check memory use and challenge each other’s findings. I use those results to decide what to test next.

**Development updates only.** Prosecco is still in testing. No public build, source package or installer is available from this page. A 6 GB GPU is below upstream’s published minimum.

## Build history

| Build | What changed | Test result |
|:--|:--|:--|
| **V5.2** | A shortcut for single memory mappings, two strategies for fitting allocations into gaps and earlier release of spare memory | I checked 16 switch combinations offline. With the mapping shortcut enabled, I saw **22.73 raw FPS** with detailed GPU timing on and **21.08** with it off in separate sessions. |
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
| V5.2 · timing on | 26m 37s | 22.73 | 45.4 | 60.19% | 17.04 FPS |
| V5.2 · timing off | 8m 48s | 21.08 | 42.0 | 75.10% | 15.88 FPS |

### V5.2 · 17 December 2026

My first V5.2 session was slower than V5 overall. Comparing similar workloads narrowed the gap. For the second session I switched off detailed GPU timing and kept basic performance tracking on. I started both runs at 1080p with DLSS Quality (720p input), XeSS 2× frame generation, 40% draw distance, 75% crowds and 65% traffic.

**The second run had more long frames in a third of the scored time.** I counted 69 frame intervals lasting at least 100 ms in under nine scored minutes, compared with 62 in over 26 minutes with timing on. Even in reports without those long intervals, 69.92% of frames in the second run missed my 24 FPS target.

I can’t tell how much the timing measurements cost. I changed cameras eight times in the second session and raised traffic to 75%. Only one early minute had a steady third-person view at the original traffic setting. It averaged 23.44 raw FPS, ahead of the 22.79 FPS I saw under those settings with timing on. The scenes could still differ.

I kept lighter scenes in both scores. With timing on, 318 of 461 reports counted. With timing off, 105 of 266 counted. I excluded 143 and 161 reports respectively because frame generation inputs were missing, including 30 and seven that also overlapped pauses. In the second run, 151 exclusions came before the first scored interval. I can’t reliably separate driving, exploration, interiors and combat in these records.

### What I found offline

Both sessions recorded skipped graphics commands. All 16 indirect command failures in the second run fell in one short report during the slowest half minute. I traced the failure path and found no automatic retry there. The records can’t tell me whether another pass covered the same pixels or whether anything disappeared on screen.

I compared 29 pairs of reports from the first run with similar draw counts and memory pressure. Of the average 2.26 ms difference in graphics time per frame, 1.22 ms remained unclassified. Building ray-tracing structures accounted for about 0.13 ms. I can’t tell whether that work was avoidable because the scenes and geometry could differ.

**Next I’ll investigate the cost of basic diagnostics.** They stayed on in both sessions, even with detailed GPU timing off. This offline work didn’t change the fork or any switches. I haven’t held a new vote.

### Earlier vote · after timing off

All 15 AI reviewers contributed and all 15 voted. Each ranking awarded 3, 2, 1 and 0 points in order. I use the vote to prioritise tests. I haven’t changed any defaults.

| Investigation after timing off | Points out of 45 | First choices |
|:--|--:|--:|
| Trace skipped graphics commands and check fallback behaviour offline | 39 | 9 |
| Group recorded graphics work and compare slow and faster periods | 27 | 3 |
| Repeat the timing comparison in reverse order with steady traffic and camera settings | 24 | 3 |
| Compare the mapping shortcut on and off with timing held fixed | 0 | 0 |

### Earlier vote · after timing on

All 15 AI reviewers ranked switching off detailed GPU timing first.

| Test | Points out of 45 |
|:--|--:|
| Switch detailed GPU timing off | 45 |
| Isolate the single mapping shortcut | 26 |
| Group graphics work offline | 19 |
| Enable the shorter texture cleanup search | 0 |

## Intel TSNC texture compression

**I’m keeping the existing renderer. I haven’t integrated TSNC.** I first ran Intel’s fallback decoder on an RTX 4050 Laptop GPU. With strict arithmetic, all 768 synthetic results matched my CPU reference. The uniform inputs could hide swapped texture channels.

I then tested Intel’s FP16 decoder on a 512 × 512 synthetic tile I created with seven channels. I designed the input features by hand and fitted only the final layer. Across six offline runs, the decoder took **about 0.43 ms extra per tile** at the median compared with either control. One control used a formula with the same inputs. The other read packed raw values. I didn’t compare against block compression or measure gameplay FPS in this test.

In an earlier research vote separate from the gameplay votes above, all 15 AI reviewers contributed and voted. Checking eligible texture memory came first with 41 of 45 points and 11 first choices. Work on the existing renderer scored 34, a trained material comparison 15 and an optional prototype 0.

I found a candidate world-surface shader in 341 of 454 detailed V5.2 graphics reports. Neither session showed which textures I could retire or how much GPU memory that would free. Other shaders may still need the originals. **Net memory savings remain unknown.** Before considering integration, I’d need to trace one material through its allocations, measure total memory and GPU time, and check detail in motion.

## Credits

Prosecco is an independent City Lab project. Credit to skuza and the [VODKA and larp contributors](https://github.com/skuza-oss/vodka#license-and-credits). VODKA is licensed under GPL-3.0-or-later.

