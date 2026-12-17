# Prosecco

I’m directing a swarm of AI agents to develop **Prosecco**, an experimental Windows fork of [VODKA](https://github.com/skuza-oss/vodka). My main goal is **a stable 30 raw FPS** on a 6 GB GPU while keeping crowds, traffic and visual detail intact. I want to sustain that frame rate while driving, exploring on foot, moving indoors and fighting. A session average of 30 FPS alone wouldn’t meet that goal.

**Game build under test · V5.2** &nbsp; | &nbsp; **Current focus · Selective TSNC** &nbsp; | &nbsp; **Parked · V5.2.2 VIrage**

[Latest experiments](#selective-tsnc) · [Latest vote](#selection-vote) · [Build history](#build-history) · [Gameplay results](#gameplay-results) · [Earlier votes](#earlier-votes)

This page tracks development progress only. My 6 GB GPU is below upstream’s published minimum.

## Selective TSNC

**Forks V5.2.3–V5.2.7 · Offline tests · 17 December 2026**

I cut the time to decode [the same asphalt surface](#intel-tsnc) by **54.7%** while matching all 33 output images from Intel’s High decoder. Standard compression was still faster. I kept the V5.2 game build unchanged. There was no new gameplay session or FPS measurement.

| Fork | What I found |
|:--|:--|
| V5.2.7 · Texture selection | I couldn’t verify visual quality in motion, reusable memory and shorter rendering waits together for any of the four asphalt layouts. |
| V5.2.6 · Decode speed | Reading shared model values from constant buffers with 8 × 16 thread groups cut the median from **1.418240 to 0.642048 ms**. My earlier standard compression result was 0.033 ms. |
| V5.2.5 · Tile cache | Packing pixels cut tile fills from 78 to 26 in a simulated turn. The first burst still needed 13 fills and a wider view overflowed the cache. |
| V5.2.4 · Original normal maps | The smaller hybrid saved 448 KiB of inputs but lost lighting accuracy at simulated distance. The sharper one used 64 KiB more than standard compression. |
| V5.2.3 · Memory reuse | After I released all originals, backing storage for the two texture pools fell in 3 of 20 simulated request sequences and grew in 4 compared with native compression. Keeping one normal map erased all three savings. |

In my desktop test on an RTX 4050 Laptop GPU, I timed only the warmed-up GPU dispatch for a 1024 × 1024 surface. That excludes uploads, setup and waits. Matching Intel’s output preserves its shading errors. I discarded an early result that skipped half the rows.

### Selection vote

**15 AI contributors · 15 voters.** Twelve recommended more research, three wanted to pause TSNC and none recommended an in-game prototype.

| What to investigate first | Points / 45 | First choices |
|:--|--:|--:|
| Trace one texture through rendering and memory reuse | 42 | 12 |
| Pause TSNC and focus on native rendering | 26 | 3 |
| Pack the sharper hybrid’s model buffers | 17 | 0 |
| Test packed tiles on the GPU | 5 | 0 |

My next check is to find one low-impact opaque surface and trace every shader that uses it. I want to see whether I can free the original, reuse the space and save more time waiting for data than decoding costs.

## Intel TSNC

**Fork V5.2.1 · Offline material test · 17 December 2026**

I used [Intel’s Texture Set Neural Compression SDK](https://github.com/intel/tsnc) to train a model on [Poly Haven’s Asphalt 02](https://polyhaven.com/a/asphalt_02). The compressed inputs needed **38.2% less GPU space**, but decoding the whole surface took **1.39 ms longer**. I also measured more error in the surface normals, which affect how light falls on the road.

| One asphalt material on an RTX 4050 Laptop GPU | Standard compression | Intel TSNC High |
|:--|--:|--:|
| Encoded data across 11 levels of detail | 3.33 MiB of blocks | 1.67 MiB file |
| GPU allocation required for the inputs | 3.438 MiB | 2.125 MiB |
| Median GPU time to decode the full 1024 × 1024 surface | 0.033 ms | 1.418 ms |
| Mean surface normal error · lower is better | 3.97° | 6.92° |

### Material test vote

**I’m keeping V5.2 unchanged.** All 15 AI reviewers contributed to the Fork V5.2.1 roundtable and all 15 voted to continue research. Nobody recommended trying TSNC in the game yet or dropping it altogether.

| What to investigate first | Points / 45 | First choices |
|:--|--:|--:|
| Trace when one texture can be freed and how long the game waits for it | 40 | 10 |
| Keep detail-sensitive maps in their original format | 24 | 4 |
| Decode small sections only when needed | 23 | 1 |
| Set TSNC aside and prioritise other rendering work | 3 | 0 |

**Next proposed check.** I want to trace which shaders still use one texture and whether releasing it sooner could prevent a reload that holds up a frame. I haven’t started that check or measured a gameplay FPS gain.

<details>
<summary>Why keeping the original normal map could erase the saving</summary>

Adding the original BC5 normal map to the unchanged High inputs would take 3,584 KiB in total. That’s **64 KiB more** than the 3,520 KiB standard layout. Packing six model buffers into one 64 KiB buffer could leave a 256 KiB saving if the encoded textures stayed the same size. That’s a projection. I haven’t built or tested the packed version.

I also checked roughly the darkest 10% of the original ambient occlusion map. On average, Intel’s reconstruction was 9.3 levels brighter on a 0–255 scale, compared with 4.6 for standard compression. Selecting dark areas can exaggerate this effect. I’d need to check crevice contrast and highlights under moving light before judging visible quality.

</details>

<details>
<summary>How I measured size, speed and image quality</summary>

I trained the High preset for 10,000 steps in 11 minutes 46 seconds. I compared it with BC1 for colour and two BC5 maps for normals and surface properties. The Intel file was 49.9% smaller than the standard block data. GPU alignment and separate model buffers narrowed the saving to 1.31 MiB of input space. Both tests also wrote a 12 MiB output buffer, excluded from the input figures. The game could still need an original texture for another shader.

I ran each method three times, timing 40 GPU dispatches per run and discarding the first eight. The table shows the median of the three warmed-up medians. This test reads the entire top level in one pass. In-game sampling varies with the camera, filtering, lighting and how often the same area is reused.

I compared the GPU outputs with the original images at the highest detail level. Higher peak signal-to-noise ratio (PSNR) means closer agreement in the stored colour values.

| GPU readback | Standard | TSNC High |
|:--|--:|--:|
| Colour | 30.82 dB | 30.93 dB |
| Roughness | 34.13 dB | 33.20 dB |
| Ambient occlusion | 33.70 dB | 27.70 dB |
| 95th percentile normal error · lower is better | 9.37° | 15.64° |

</details>

<details>
<summary>Why I tried TSNC · earlier experiments and memory pressure</summary>

I first checked Intel’s fallback arithmetic against a CPU reference. All 768 synthetic values matched under strict arithmetic, though uniform inputs could hide swapped channels. On a separate 512 × 512 synthetic tile, the FP16 decoder cost about 0.43 ms more per tile than either of two simple controls across six runs. I fitted only the final layer in that experiment.

A world-surface shader appeared in 341 of 454 detailed graphics reports. None of my three V5.2 sessions identified which allocations I could release. In Light Monitoring, 57 of 60 scored GPU memory readings reached or exceeded budget.

Before the asphalt test I modelled replacing half the occupied texture pool at half size with 8 MiB overhead. Freeing every replaced original would save a median 203 MiB and bring 10 of 57 pressured readings below budget. Keeping a quarter of the original bytes would cut that to 97 MiB and two readings. Neither scenario cleared any of the final 19 Balanced readings. These are estimates for a hypothetical pool, separate from the measured asphalt result.

</details>

## VIrage

**Fork V5.2.2 · Benchmark adapter · Parked**

I explored camera replay in parallel with TSNC. The stock collector would change the emulated console and drop the monitoring switches I wanted to compare. My adapter produced two matching launch plans apart from the intended diagnostic switch and isolated paths. It rejected 28 altered plans and an inherited override.

I haven’t run a replay. Before using one, I need to verify save isolation, effective settings and alignment with raw engine frames. A camera pass could supplement normal play, especially for comparing monitoring costs. I’ll still test exploration and combat directly.

## Build history

Read from top to bottom. **V5.2.1 through V5.2.7 identify experiments on the V5.2 baseline.** I haven’t shipped any of them as new game builds.

| Stage | What I changed | What I observed |
|:--|:--|:--|
| Before V1 | Tested profiling, stall detection and scheduling, then restored the original VRAM patch | No paired stock run |
| V1 | Added measurements and a timed texture repacking comparison | **15.15 raw FPS** over 12 minutes downtown. Pausing repacking showed no clear benefit. |
| V2 | Reduced draw batches and repeated setup, reused gaps, shrank memory blocks, spread cleanup across frames and retained recent textures | **18.00 raw FPS** over five minutes downtown. Draw distance and texture settings also changed. |
| V3 | Added temporary texture lookup and hints for repeated failed memory checks | **24.20 raw FPS** in mixed play. Only six of 3,450 searches used the lookup. |
| V4 | Used 256 KiB geometry blocks, briefly reused empty blocks and shared full-precision positions for ray tracing | **25.48 raw FPS** in mixed play. One busy sample needed about 99 MiB less geometry space. |
| V5 | Moved to VODKA 0.7.7, adopted adaptive draw submissions and kept V4 geometry changes | **26.51 raw FPS** in mixed play at DLSS Quality. |
| V5.1 | Added GPU timing, skipped draw counts, texture detail tracking and an optional shorter cleanup search | Checked four switch combinations offline. No separate gameplay score. |
| V5.2 | Added a single-mapping shortcut, two ways to fit allocations into gaps and earlier release of spare memory | Checked 16 switch combinations offline. I then played [three sessions](#gameplay-results) with single mapping enabled. |
| [V5.2.1](#intel-tsnc) | Trained and measured Intel TSNC on real asphalt | Smaller GPU inputs, slower full-surface decoding |
| [V5.2.2](#virage) | Adapted VIrage launch planning | Offline checks only. Parked while I focus on Intel TSNC. |
| [V5.2.3–V5.2.7](#selective-tsnc) | Tested memory reuse, hybrid textures, tile caching, decoding and texture selection | Faster High decode. No asphalt layout qualified for in-game use. |

## Gameplay results

I test driving, on-foot exploration, interiors and combat. Separate sessions cover different scenes, routes and settings, so their averages can’t isolate the effect of one change. Raw FPS counts rendered frames. The 2× column estimates displayed FPS with frame generation.

| Session in order | Scored time | Raw FPS | Est. 2× FPS | Below 24 FPS | Slowest 30 s |
|:--|--:|--:|--:|--:|--:|
| V5 · Quality | 14m 24s | 26.51 | 53.0 | 29.67% | 19.23 FPS |
| V5.2 · 1. Detailed timing | 26m 37s | 22.73 | 45.4 | 60.19% | 17.04 FPS |
| V5.2 · 2. Timing off | 8m 48s | 21.08 | 42.0 | 75.10% | 15.88 FPS |
| V5.2 · 3. Light Monitoring | 14m 21s | 20.89 | 41.7 | 56.73% | 14.16 FPS |

I keep the 24 FPS threshold for comparison with earlier tests. In Light Monitoring, a smaller share of frames fell below that threshold, yet long pauses became more frequent. Small differences between the last two runs reversed when I changed how closely I matched their workloads. I can’t attribute a gain or loss to monitoring.

<details>
<summary>V5.2 session notes · settings, coverage and long frames</summary>

I used 1080p output, 2× XeSS frame generation, 40% draw distance and 75% crowds across all three sessions on 17 December 2026.

1. **Detailed timing.** I started at DLSS Quality with 65% traffic. I counted 62 intervals of at least 100 ms. Matching similar workloads narrowed the gap to V5.
2. **Timing off.** I disabled detailed GPU timing, kept basic tracking, changed cameras eight times and raised traffic from 65% to 75%. I counted 69 long intervals. Even in reports without those intervals, 69.92% of frames missed the target. One steady early minute at the original settings averaged 23.44 raw FPS versus 22.79 with timing on.
3. **Light Monitoring.** I also disabled extra diagnostics, losing exact skipped command counts. I kept 75% traffic, switched between Quality and Balanced three times and changed cameras six times. Both the best and worst half minutes came on Balanced, at 27.56 and 14.16 raw FPS. I counted 422 long intervals, or 29.4 per minute versus 7.8 with timing off.

I scored 318 of 461 reports, 105 of 266 and 171 of 200 respectively. The excluded reports lacked frame generation inputs. Of those, 30, seven and five respectively also overlapped pauses. In the second session, 151 exclusions came before the first scored interval. I kept lighter scenes and setting changes in the overall scores, and broke continuous windows at gaps and setting changes. The logs can’t reliably separate the chase, combat or other activities.

</details>

<details>
<summary>Graphics work and skipped commands</summary>

I compared 29 pairs of reports from the first V5.2 session with similar draw counts and memory pressure. Of the 2.26 ms average difference in graphics time per frame, 1.22 ms remained unclassified. Ray-tracing structures accounted for about 0.13 ms. The geometry could still differ.

Both early sessions recorded skipped commands. All 16 indirect command failures in the second session fell in one report during its slowest half minute. I found no automatic retry there. I can’t establish whether another pass covered those pixels or whether anything disappeared on screen.

</details>

## Earlier votes

I use team rankings to decide what to investigate. Each round had 15 AI contributors and 15 voters. Rankings awarded 3, 2, 1 and 0 points. A vote doesn’t change game defaults.

<details>
<summary>Gameplay votes in order · Detailed timing → Timing off → Light Monitoring</summary>

| After | Investigation | Points / 45 | First choices |
|:--|:--|--:|--:|
| Detailed timing | Switch detailed GPU timing off | 45 | 15 |
| | Isolate single mapping | 26 | 0 |
| | Group graphics work offline | 19 | 0 |
| | Enable shorter texture cleanup search | 0 | 0 |
| Timing off | Trace skipped commands and fallback behaviour | 39 | 9 |
| | Group graphics work and compare slow and fast periods | 27 | 3 |
| | Reverse the test order with steady traffic and camera | 24 | 3 |
| | Compare single mapping on and off with timing fixed | 0 | 0 |
| Light Monitoring | Check VIrage compatibility offline | 34 | 6 |
| | Repeat normal play at fixed DLSS Quality | 26 | 4 |
| | Trace graphics costs by category | 21 | 3 |
| | Check which textures TSNC could replace | 9 | 2 |

</details>

<details>
<summary>Intel research vote before the asphalt test · check memory first</summary>

| Investigation | Points / 45 | First choices |
|:--|--:|--:|
| Identify texture memory that could be released | 41 | 11 |
| Investigate the existing renderer | 34 | 4 |
| Compare a trained material | 15 | 0 |
| Add an optional prototype | 0 | 0 |

I checked the saved data first, then chose to prioritise the [real material comparison](#intel-tsnc) while leaving VIrage parked.

</details>

## Credits

Prosecco is an independent City Lab project. Credit to skuza and the [VODKA and larp contributors](https://github.com/skuza-oss/vodka#license-and-credits). VODKA is licensed under GPL-3.0-or-later.
