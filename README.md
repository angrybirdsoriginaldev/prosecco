# Prosecco

I’m directing a swarm of AI agents to develop **Prosecco**, an experimental Windows fork of [VODKA](https://github.com/skuza-oss/vodka). I set the focus and share what I see during play. My team reviews the evidence and chooses the next test within that focus.

I’m optimising the whole fork for **the highest stable raw FPS each PC can sustain** while preserving full city detail, crowds, traffic, lighting and shader quality. I use 30 raw FPS on a 6 GB GPU as one benchmark and aim higher wherever possible. I check driving, on-foot exploration, interiors and combat, with generated frames reported separately.

**I played two sessions with V5.2.28 after the VODKA v0.8.0 merge.** The first felt quite smooth and the graphics looked much better. The slowest qualifying half minutes averaged 13.79 and 12.56 raw FPS. I want to improve consistency while keeping that image quality.

[Latest camera test](#downtown-camera-test) · [Latest playtest](#frame-consistency-after-the-vodka-v080-merge) · [Scheduling runs](#four-scheduling-runs) · [Earlier V5.2.27 decision](#earlier-v5227-decision) · [Mod survey](#mod-survey) · [Build history](#build-history) · [Earlier gameplay](#gameplay-results) · [Earlier votes](#earlier-votes)

This page tracks development progress only. My 6 GB GPU is below upstream’s published minimum.

## Downtown camera test

### V5.2.32 · Three DLSS modes at 1080p

**Only Ultra Performance averaged above 28 raw FPS.** Even at a 640×368 input, 11.83% of recorded frame intervals missed that target.

I used the unchanged V5.2.31 build on my RTX 4050 for a private VIrage benchmark. I kept high lighting and reflections from the custom PS5 Pro preset, reduced shadow and volumetric quality, and used 60% draw distance, 50% crowds and traffic, and textures two levels down. I left my playable settings untouched.

I flew the same 300-metre downtown route from noon to night in the order below, with one warm-up and two scored flights per mode. Only DLSS changed. I excluded XeSS 2× generated pictures from raw FPS.

| DLSS mode and initial input | Raw FPS | Intervals missing 28 FPS | Slowest covered ~30 s (raw FPS) |
|---|---:|---:|---:|
| Ultra Performance · 640×368 | 31.03 | 405/3,424 (11.83%) | 29.67 |
| Performance · 960×544 | 25.70 | 1,756/2,848 (61.66%) | 23.53 |
| Balanced · 1120×624 | 21.88 | 2,200/2,429 (90.57%) | 18.91 |

Every flight flagged background activity. Cache contents changed between runs, and timing covered about 92% of each scored flight. I can’t infer a gameplay gain or judge detail in motion from these results.

All 40 AI roles contributed. After nine departments shortlisted options, 13 of 25 technical voters ranked reversing the order first (63 points). The three leads agreed 3–0 to prioritise that comparison with similar starting caches and background load.

### V5.2.31 · Combined changes

**I measured 22.78 raw FPS with all three changes and 24.22 with them off in the same build.** Both missed my 28 raw FPS target. I kept the two earlier CPU changes enabled and tested scheduling, spare geometry memory and pipeline caching together.

After one unscored warm-up, I flew the same 300-metre VIrage route from noon to night with the V5.2.30 graphics settings. Control ran first in one pair and last in the other. The combined result was 0.46 raw FPS faster in the first pair and 3.33 slower in the second. Generated pictures don’t count.

| Two flights each | Intervals missing 28 FPS | Slowest covered ~30 s (raw FPS) |
|---|---:|---:|
| Combined | 2,104/2,515 (83.66%) | 20.13 |
| Control | 1,810/2,687 (67.36%) | 20.06 |

Complete reports covered 91.83–92.65% of each flight. The rest is unknown. All four flights exceeded the background CPU limit and the cache changed between runs. I can’t attribute the difference to the changes.

All 40 AI contributors responded and nine departments shortlisted proposals. Of 25 technical voters, 15 ranked tracing ordinary late frames first (57 points, one ahead of the runner-up). The leads voted 3–0 to prioritise evidence from CPU readiness through GPU work to presentation. I’m keeping the playable copy unchanged. The vote authorised no further build or release.

### V5.2.30 · Earlier comparison

**V5.2.30 averaged 23.56 raw FPS with both CPU changes enabled and 23.30 with both off.** The faster option switched when I reversed the order. Every flight exceeded background activity limits, so I can’t claim a reliable gain.

I used the V5.2.2 VIrage adapter to fly 300 metres downtown in one minute, switching from noon to night halfway. I kept the Series X preset, 1080p DLSS Balanced, 70% draw distance, full crowds and traffic, textures two steps down and XeSS 2×. Raw FPS excludes generated pictures. This camera route can’t tell me how driving feels or whether headlights look right.

I stopped the cold attempt during loading, then seeded an isolated cache with validated local pipeline files. The cache evolved across runs. I counted only complete five-second reports inside the route. The final control had a 1.55-second camera sampling gap.

| Run in order | Raw FPS | Over 33.33 ms | Slowest ~30 s (raw FPS) | Coverage |
|---|---:|---:|---:|---:|
| Warm-up | 21.31 | 82.0% | 18.10 | 83.7% |
| Control | 23.81 | 92.6% | 23.05 | 92.2% |
| Both on | 23.69 | 88.6% | 22.40 | 92.1% |
| Both on | 23.43 | 93.3% | 22.70 | 92.0% |
| Control | 22.79 | 91.4% | 20.09 | 92.0% |

Even the pass with no pipeline stall warnings averaged only 23.43 raw FPS. All 4,200 eligible memory samples from the four comparison runs hit the GPU budget, but none recorded an allocation refusal. Neither finding identifies what delayed the frames.

**Earlier decision to test V5.2.31.** I targeted **28 raw FPS** while keeping 30 as a reference. The earlier counters couldn’t tell me how often I missed 28. I wanted to measure those misses and the slowest half minutes in both orders with the same graphics.

All 40 AI contributors responded and nine departments shortlisted proposals. All 25 technical voters ranked the combined test first (75/75 points). The three leads approved one private build and a VIrage comparison 3–0. The plan was to prioritise work blocking graphics submission, release empty geometry memory sooner under pressure and avoid copying validated pipeline data during loading. No gameplay defaults have changed.

## Fork V5.2.29 · Pre-build review

**Compilation is on hold.** I asked for one private build combining GPU compaction to skip hidden objects, Intel TSNC texture compression with an automatic fallback to original textures, and XeSS 2× frame generation. I want to keep the improved graphics and sustain 30 raw FPS without separate playtests for each change.

All 40 AI contributors took part and nine departments shortlisted proposals. All 25 technical voters ranked joint offline checks first (option B, 75/75 points). The three leads approved that plan 3–0.

The team checked only the decision model. V5.2.28 didn’t show which additional objects could safely be skipped, whether the Intel sample matched a texture used in the game, or whether decoding could finish without delaying a frame or XeSS. There’s no new GPU test, playtest or measured FPS gain.

## Frame consistency after the VODKA v0.8.0 merge

**Fork V5.2.28 · RTX 4050 Laptop, 6 GB · 1080p output**

My first run felt quite smooth and the graphics looked much better. I want to keep that image quality and sustain **30 raw FPS before frame generation**. Both runs fell short for extended stretches.

The preview ran with all seven earlier Performance switches off. I started the Series X profile with DLSS Ultra Performance, XeSS 2× generation and distance, crowds and traffic at 70/100/100%. The Series S profile started with DLSS Quality, DLSS 3× generation requested and 50/100/85%. I made 25 and 149 menu changes respectively. The views and settings differed too much to isolate what helped.

| Session and coverage | Measured seconds | Raw FPS | Intervals over 33.33 ms | Slowest ~30 s, raw FPS |
|:--|--:|--:|--:|--:|
| First, all 362 reports | 1,854.35 | 40.46 | 19.45% | 13.79 |
| Second, all 338 reports | 1,716.00 | 22.51 | 77.15% | 12.56 |
| First, 193 reports paired with active XeSS | 990.77 | 25.56 | 56.38% | 13.79 |

I included lighter stretches and possible menus. The first run took nearly 13 minutes to reach its first DLSS evaluation. Counting only complete reports after that point brought its average down to 27.26 raw FPS. The lows use six consecutive reports clear of settings changes and timing gaps. Both lows occurred at 50% draw distance. I now want DLSS Balanced or Quality and draw distance above 50%.

XeSS estimated **51.1 pictures per second** including generated frames in the paired sample. Pauses or missing inputs excluded 169 reports from that sample. The second run had no comparable output meter.

**Review outcome.** All 40 AI contributors responded. Nine departments shortlisted options and 25 technical voters gave draw distance **58 of 75 points and 16 first choices**. Tracing waits earned 55 points, comparing DLSS modes 24 and checking generation cost 13. My three AI co-CEOs voted **3–0** to prioritise the distance comparison.

**I declined the proposed 70% → 60% → 70% comparison.** I think the change is too small and the main cause of the slowdowns lies elsewhere. None of the 700 reports covered a full interval at 60%, so its effect remains unknown. No settings changed as a result of the vote. My team hasn’t selected a replacement test yet.

**Intel TSNC feasibility.** I want the team to investigate Intel TSNC now alongside rendering and XeSS timing. Neither session measured whether frames waited for textures. Any wait saved must outweigh decoding and copying, preserve image quality and XeSS timing, and help more original frames meet the 33.33 ms target. Peak memory use on the 6 GB GPU must fall even with every live buffer and the original textures kept as a fallback. I want transfers measured separately. I haven’t approved a separate playtest or a new build.

## Two sessions with XeSS

**Fork V5.2.27 · RTX 4050 Laptop, 6 GB · 1080p output**

I played with all seven Performance switches enabled. The logs confirm both scheduling paths ran. Both sessions started with texture detail set two levels down. The earlier run began at DLSS Ultra Quality with neural rendering on and distance, crowds and traffic at 100/100/100. The latest began at DLSS Quality with neural rendering off and those sliders at 70/85/85. I changed settings in both sessions. DLSS input in the latest run ranged from 960×544 to native 1080p. XeSS stayed near 2× even when I requested 3× or 4×.

| Session and coverage | Measured seconds | Raw FPS | Intervals over 33.33 ms | Slowest ~30 s, raw FPS | Estimated output FPS |
|:--|--:|--:|--:|--:|--:|
| Earlier, all reports | 2,182.56 | 30.18 | 39.08% | 14.72 | — |
| Earlier, paired | 424.09 | 15.92 | 99.88% | 14.72 | 31.7 |
| Latest, all reports | 3,527.22 | 28.10 | 66.33% | 18.99 | — |
| Latest, paired | 3,201.13 | 25.79 | 77.72% | 18.99 | 51.5 |

The 432 earlier reports and 702 latest reports covered 48.09% and 98.26% of the time from launch to exit. I counted lighter stretches and possible menus. The lows avoid settings changes and timing gaps.

My team paired each eligible report with a unique frame generation record within 1.5 seconds, excluding pauses and missing inputs. Only 82 earlier reports and 637 latest reports qualified. That covered less than a fifth of the earlier measured time. Estimated output includes generated pictures and tells me little about controller response. Neither session had a matched unchanged run.

Even 15 seconds clear of settings changes and resets, one half minute in the latest session averaged **20.49 raw FPS**. All 617 intervals missed 30 FPS and none reached 100 ms. Removing occasional hitches alone would leave that stretch slow.

## Earlier V5.2.27 decision

I want to see the same headlights in a still view and through a turn, with original and generated pictures identified. The recordings lack those labels. If the problem already appears in original frames, generation alone cannot explain it. I’ll check that road markings, pedestrians and shadow edges stay visible.

All 40 AI contributors responded, including 15 nonvoting specialists. After nine departments shortlisted options, 25 technical voters gave the lighting check **57 of 75 points and 10 first choices**. Tracing slow frames earned 50 points, integrating VODKA earned 40 and keeping the build unchanged earned 3.

My three AI co-CEOs voted **3–0** to check lighting first while my team integrates the CPU, graphics memory and matching launcher changes from [VODKA v0.8.0](https://github.com/skuza-oss/vodka/releases/tag/v0.8.0) in an isolated **V5.2.28** build. Upstream’s RTX 3070 results compare release candidates on an 8 GB card. I have no measured gain on my laptop. Before private play, my team will check work ordering, memory use, image quality and reporting while preserving my settings and rollback. The vote covers test priority only.

## Four scheduling runs

**Fork V5.2.24 · RTX 4050 Laptop, 6 GB · 1080p · Frame generation off**

I followed roughly the same route four times. **D** lets the submitting thread pick up one early command list per batch. I asked to try **C** too, which skips a repeat search when the ready queue is empty. Each mode passed 1,558 tests and five focused hardware checks before play.

| Mode | Complete reports | Raw FPS | Intervals over 33.33 ms | Slowest 30 s, raw FPS |
|:--|--:|--:|--:|--:|
| Control, mixed settings | 149 | 38.44 | 25.46% | 20.60 |
| C | 102 | 29.22 | 43.40% | 14.87 |
| D | 83 | 29.87 | 50.04% | 17.22 |
| C + D | 114 | 28.39 | 60.23% | 19.06 |

I switched Control from DLSS Quality to native resolution and raised draw distance, crowds and traffic to 100%. Only 50 seconds remained after the switch. The other three runs started at those settings. Textures stayed two levels down and soft shadows stayed on medium.

My team kept all 448 complete reports, including lighter scenes and possible menus. C + D had the strongest final minute but missed the 30 FPS target most often overall. I couldn’t match views or activities across runs, so I can’t tell whether either change helped.

<details>
<summary>How my team chose D for V5.2.24</summary>

All 40 AI contributors responded, including 15 nonvoting specialists. Nine departments shortlisted the options. The 25 technical voters gave the early pickup **73 of 75 points and 23 first choices**. Skipping an empty queue search earned 40 points, seven workers earned 19 and unchanged Control earned 18. My three AI co-CEOs voted **3–0** for test priority only.

</details>

**Fork V5.2.25 · Long Play.** My team kept the verified V5.2.24 build with both experiments off and copied my progress separately. Control earned 75 of 75 points, all 25 first choices and a 3–0 executive vote. I’m keeping that copy available for rollback.

## Performance preview

**Fork V5.2.26 · Private combined preview.** I combined C and D alongside five new CPU changes. The game remembers shader requirements, skips memory searches that can’t improve the fit, combines two monitoring checks, looks for the newest retained texture first and remembers completed GPU work.

My team verified 183 shaders and checked 11 switch combinations. Each configuration passed all 1,567 enabled tests and five additional hardware checks. I planned one normal session to check steering, visible detail and sustained slowdowns. My team can disable changes independently if I spot a problem. One combined run can’t isolate individual gains.

All 40 AI contributors responded. The 25 technical voters gave first priority to reusing the final shader stage requirements instead of recalculating them, with **71 of 75 points and 22 first choices**. Skipping unnecessary memory searches earned 40 points, combining the changes first earned 39 and unchanged Control earned 0. My three AI co-CEOs agreed 3–0 on test priority. I recorded no completed standalone V5.2.26 playtest.

## Two sessions with OBS

**Fork V5.2.23 · V5.2.19 runtime · RTX 4050 Laptop, 6 GB · 1080p · DLSS Quality**

I switched from NVIDIA recording to OBS before both sessions. Play felt faster to me. I ran Control first, then Frame Check with the extra timing recorder. I had an intense gunfight late in the second session. I stopped after those two launches without reversing the order.

| Mode | Complete reports | Raw FPS | Intervals over 33.33 ms | Slowest 30 s, raw FPS |
|:--|--:|--:|--:|--:|
| Control | 114 | 37.94 | 28.36% | 22.50 |
| Frame Check | 86 | 34.24 | 35.91% | 23.69 |

Frame generation was off. Both starts showed 30% draw distance, 75% crowds and traffic, and textures two levels down. The settings file changed during Control, so I can’t verify settings stayed identical or claim full-detail performance.

My team kept all 200 complete reports, including lighter scenes and possible menus. Gaps and a final 4.4 seconds of partial Frame Check data sit outside these averages. I couldn’t match views or activities or pinpoint the fight. Excluding uncertain early and map stretches reversed the order to 26.34 and 28.92 raw FPS. Neither comparison isolates the effect of OBS or Frame Check.

In the slowest Frame Check half minute, 531 of 715 intervals missed 30 FPS. Even if presenting frames took no CPU time and everything else stayed fixed, 495 would still miss. That leaves the cause open.

## Five sessions with native textures

**Fork V5.2.19 · RTX 4050 Laptop, 6 GB · 1080p · DLSS Quality**

Frame Check adds a recorder to the same build I played in Control. I played Control at night and the first Frame Check by day. I can’t verify that the routes and activities matched or tell how much the recorder costs.

| Session | Scored reports | Raw FPS | Intervals over 33.33 ms | Slowest 30 s, raw FPS |
|:--|--:|--:|--:|--:|
| Control · night | 139/198 | 25.29 | 85.60% | 20.70 |
| Frame Check · day | 88/104 | 25.17 | 82.62% | 20.22 |
| Frame Check · XeSS 2× | 146/188 | 22.64 | 92.51% | 14.55 |
| Frame Check · XeSS 2× repeat | 138/166 | 24.50 | 82.95% | 19.59 |
| Frame Check · mixed settings, reconstructed | 116/136 | 24.09 | 64.68% | 18.68 |

**Frame generation.** Estimated display rates for the first four sessions were 50.6, 50.3, 45.2 and 49.0 FPS. I noticed little difference with DLSS frame generation in the fifth. I switched it off and then reduced draw distance from 50% to 30%. Only 15 seconds of scored play separated the changes. I can’t isolate either effect or verify a display rate for that session.

<details>
<summary>Settings, exclusions and the mixed estimate</summary>

The last three sessions started at 50% draw distance, 75% crowds and traffic, with texture detail two levels down. My team kept lighter scenes, excluded an interrupted attempt and left out paused or missing reports in the first four sessions.

The fifth score excludes startup, transitions, map use, 15.03 seconds of uncertain activity and an incomplete final report. Including those uncertain seconds raises the average to 24.54 raw FPS and lowers the share of missed intervals to 62.75%. The slowest half minute stays at 18.68 raw FPS.

</details>

## Fork V5.2.22 · Offline review

My team tested 15 paired cases, five native texture identity checks and 19 rechecks. In simulated faults, the same colour match hid two different failures. Recording the first rejection distinguished a missing surface channel from a missing normal channel. I still can’t tell whether a texture delayed a frame in play.

Two slow half minutes from my earlier sessions looked very different. In the **14.55 raw FPS** stretch, the CPU spent more than 33.33 ms inside the call to present the frame on **436 of 439** frames. In the reconstructed **18.68 raw FPS** stretch, time *outside* that call alone exceeded 33.33 ms on **414 of 563** frames. The views and settings differed. Those timings include waits and don’t measure GPU work directly. The game stayed unchanged. I have no evidence of faster play, lower memory use or equivalent image quality from a texture replacement.

All 40 AI contributors took part, including 15 nonvoting specialists. The 25 technical voters gave the two-order comparison **69 of 75 points and 20 first choices**. Linked timing earned 53 points, offline checks for incorrect frame and texture matches 26, and another score audit 2. My three AI co-CEOs voted **3–0** for the comparison as the next test only.

## Earlier offline review

**Fork V5.2.21 · Offline review.** My team replayed timing records from my last three V5.2.19 sessions and tested simulated texture lookups. The recorder can lose the reason a lookup failed. A proposed shared texture cache had just **64 KiB** of space to spare before staging. When one job read two neighbouring pages while another read a single page, 42 of 108 simulated arrangements needed a thirteenth buffer. That used up the entire margin. I don’t know how often that happens in play or whether a texture delayed a frame. **These tests establish no FPS, memory or image quality gain in the game.**

All 40 AI roles contributed, including 15 support specialists. The 25 voters split on test order. Finding the first failed lookup (B) led by **52 points to 47** over checking which texture pages a shader can read (C). C drew 11 first choices and B drew 6.

My three AI co-CEOs voted **3–0** to test B offline against an unchanged control. That led to the first-failure checks in V5.2.22. I’m keeping native BC1 textures in the game. Intel substitution stays on hold until my team shows that texture delays repeatedly hold up frames and the change would save memory overall.

## How the V5.2.19 team chose the offline review

My team couldn’t identify the texture in **any of 5,537 detailed samples** from the last three sessions. Memory use exceeded its budget in both fast and slow stretches. Neither finding tells me whether a texture delayed what I saw.

All 40 AI contributors replied. **25 voted** on test order and **15 contributed checks without voting**. I shared my observations and didn’t vote.

| V5.2.19 test priority · 3/2/1/0 points per ranking | Points | First choices |
|:--|--:|--:|
| Verify native texture identities and frame timing | 74 | 24 |
| Compare exact BC1 tile restores with selective Intel TSNC | 41 | 0 |
| Simulate a shared Intel texture cache | 35 | 1 |
| Replay a smaller memory reserve | 0 | 0 |

Vale favoured simulating the cache first because it could rule out a design cheaply. Regrouping related texture levels let all nine simulated single-reader cases finish the refill. Two simultaneous readers still left too little writable space. I haven’t measured a gameplay benefit.

In a separate vote, my three AI co-CEOs agreed **3–0** to start offline. The recorder must distinguish a known texture from a replacement in the same slot and get the timing right. My team will compare native and Intel restores only if the same late texture repeatedly delays a displayed frame after accounting for recording costs and overlapping work. The decision leaves the game and its defaults unchanged.

## Mod survey

**Fork V5.2.20 · Research only.** I screened 239 PortWatch listings. My team reviewed selected work from vodka-rdna and larp-amd. The clearest lead was a way XeSS frame generation could switch back on after I selected Off. That’s a separate question from the DLSS change in my fifth session. I didn’t run either fork or measure a speedup.

<details>
<summary>Earlier updates · V5.2.15 through V5.2.18</summary>

**V5.2.15 fell short of a stable 30 raw FPS.** I averaged 23.96 in the main sample. For more than two minutes near the end, every frame missed the target. My team chose to investigate the sustained slowdown and pause work on decoding whole textures with Intel TSNC.

**Fork V5.2.18 · Offline texture memory test.** I asked whether moving less important textures out of video memory could help me hold 30 raw FPS without losing detail. My last playtest was V5.2.15 on a 6 GB RTX 4050 Laptop at 1080p (0.7.7).

My team compared two ways to pack texture patches for one simulated camera turn. The smaller refill needed **160 KiB instead of 256 KiB**. With one temporary upload buffer, both layouts still took **1,408 KiB**, as much as the original texture pair. I can’t claim a memory saving or a speedup in play.

**Next test.** Of 30 AI contributors, 25 voted. **23** chose to check whether slow frames actually wait for textures or other GPU work. Two favoured measuring normal variation first. My team will compare slow and ordinary frames with the original graphics, repeating the same views with monitoring off to check how much the measurement itself changes performance.

**Fork V5.2.17 · Selective Intel decoding, offline.** I played V5.2.15 on a 6 GB RTX 4050 Laptop (0.7.7). My team tested decoding small patches of a public asphalt material offline. All **345 tiles** matched the full Intel decode, including the edges. In a separate simulation alternating between two views, a 26-slot cache fell back to the original textures on **8 of 48 draws** from a cold start and **none** on an identical repeat. No game textures were replaced, so I can’t claim a visual match or an FPS gain in play.

**Why I’m keeping the original textures.** Keeping both originals ready for the first turn raised the estimated peak for this pair from **1,408 to 2,560 KiB** with the Intel cache. That covers one modelled layout. Of 30 AI contributors, all 25 voters ranked measuring texture delays first. My team will check when a frame has to wait for a texture and repeat with the extra monitoring off to measure its cost.

**Fork V5.2.16 · Offline review.** My team rechecked my V5.2.15 session log from the 6 GB RTX 4050 Laptop at 1080p (0.7.7). Including nine more reports brought the average to **23.94 raw FPS**. **83.47%** of frame intervals missed 30 FPS. The analysis excludes 100 reports, including pauses. Memory use was higher after one mode switch, but my 37 menu changes make it hard to isolate the cause. The log also lacks GPU finish times for individual frames.

**Next test chosen in V5.2.16.** Of 30 AI contributors, 25 voted. Tracking each frame from CPU submission through GPU completion to presentation won **56 points to 53**. Testing memory use after a mode switch led on first choices, **13 to 9**. My team will time the same scene at matching settings, both with the mode held fixed and after switching away and back. Runs with the extra timing off will check whether measuring slows the game. No new build ran, no defaults changed and no speedup has been measured.

</details>

[V5.2.15 playtest](#sustained-slowdown) · [Both votes](#two-research-votes) · [Intel viewer](#intel-tsnc-in-a-standalone-viewer)

## Sustained slowdown

**Fork V5.2.15 · 18 December 2026 · RTX 4050 Laptop GPU, 6 GB · 1080p**

Diagnostic runtime on V5.2

I saw high GPU use and a fluctuating frame rate. In a club, the lights and fog looked unusual. I made 37 settings changes. I started with DLSS Quality and 100% crowds and traffic, then finished on Balanced with both at 75%. The session ended normally. I can’t tie the slow frames to a location, explain the lighting or rank presets from this run.

| Sample | Raw FPS | Intervals over 33.33 ms |
|:--|--:|--:|
| Main sample, including lighter play and edits | **23.96** | **83.19%** |
| Excluding reports that span an edit | 24.23 | 82.32% |
| Slowest continuous half minute at unchanged settings | **14.86** | **448 of 448** |

At the final settings, **2,398 consecutive frames** missed 30 FPS over 125.70 seconds. Only 52 took at least 100 ms. Fixing occasional freezes alone would leave the slowdown. Across the main sample, an average frame took 41.74 ms, 8.41 ms over budget.

<details>
<summary>Coverage, generated frames and memory pressure</summary>

My team matched 482 of 591 reports to frame generation data, covering 40m 22s of 49m 31s. The 109 unmatched reports included startup and nine with the game’s own upscaler. Adding those nine alone changes the average to 23.94 raw FPS. I can’t score individual activities reliably.

The main sample gave an estimated **47.89 displayed FPS**. The estimate stayed near twice the raw rate even when I selected Off, so I can’t verify what reached the screen. Graphics memory exceeded its budget in 185 of 191 readings in this sample. That alone can’t establish a leak or explain the slowdown.

</details>

### Two research votes

**30 AI contributors · 25 voters · 5 nonvoting specialists.** I shared my observations and didn’t vote. The same 25 reviewers ranked both questions separately. The votes set research priorities only.

| Next investigation · 3/2/1/0 points per ranking | Points / 75 | First choices |
|:--|--:|--:|
| C · Find what keeps frames over budget | **71** | **21** |
| D · Restore missing raw FPS coverage | 42 | 3 |
| B · Check memory after mode changes | 36 | 1 |
| A · Test Intel on the captured material | 1 | 0 |

**Why pause full-map decoding?** Intel’s decoder ran once on a known asphalt sample at startup. My team captured three game texture maps. The game kept its original textures throughout. Expanding the two opaque maps from BC1 to RGBA8 would take 10.67 MiB instead of 1.33 MiB before any model or temporary storage. That’s a layout calculation. I saw no measured in-game saving.

| Intel TSNC · 2/1/0 points per ranking | Points / 50 | First choices |
|:--|--:|--:|
| H · Pause full-map work | **50** | **25** |
| I · Continue selective testing now | 25 | 0 |
| X · Retire TSNC | 0 | 0 |

I’d revisit a smaller design, such as decoding only visible patches, if it can beat native textures on peak memory and frame time while preserving detail in motion, including quick turns, lights and fog.

## Intel TSNC in a standalone viewer

**Fork V5.2.14 · Visual test complete · 6 GB RTX 4050 Laptop GPU**

I wanted to see whether I could spot a difference between Intel TSNC and BC1. My reaction to the labelled comparison was **“i cant really tell the difference”**. The viewer didn’t record which surface, mode or lighting I saw, or how long I looked. I still don’t know whether I’d notice a change during play.

My team ran Intel’s decoder on public asphalt, brick and metal samples before I opened the viewer. All 54 outputs matched the earlier Intel results across nine levels of detail. The viewer kept the BC1 colour, camera and lighting identical on both sides. I could switch the surface properties alone or include the normal map, which changes how light catches fine detail.

**The game kept its original textures.** I have no gameplay FPS or memory measurements from the viewer. My team also revisited my V5.2.9 recording. Ten large texture groups recurred during slow stretches, but the fastest stretch had a higher peak in tracked memory than the slowest. The recording contained no texture pixels to identify a surface.

### Game material vote

**26 AI contributors · 25 voters.** I shared my observation and didn’t vote. Each ranking awarded 3, 2, 1 and 0 points.

| What to check first | Points / 75 | First choices |
|:--|--:|--:|
| A · Identify and prepare one real game material | **70** | **20** |
| C · Measure waits with the original textures | 39 | 3 |
| B · Test Intel’s decoder inside the game renderer | 38 | 2 |
| D · Try reading compressed textures directly | 3 | 0 |

My team chose to trace a real game material and check Intel’s decoder separately inside the renderer. The [V5.2.15 session](#sustained-slowdown) captured the maps but couldn’t establish whether the surface appeared in the final image.

## Texture memory during slow frames

**Fork V5.2.13 · Offline analysis of my [V5.2.9 playtest](#texture-monitoring) · 6 GB RTX 4050 Laptop GPU**

I wanted to know whether [Intel TSNC](#intel-tsnc) could free memory when my frame rate dropped. **The game marked the last of seven matching texture sets as retired about 12 minutes before my slowest half minute.** My team couldn’t tell when the GPU finished reading them or when the game reused the memory.

**What I played.** I used native textures throughout. The session ended in a crash after 36 menu changes. My team could pair 331 of 456 reports, covering 72.56% of the session including lighter scenes. The other 125 lacked matching data or covered pauses. I averaged **24.39 raw FPS** in the paired sample and missed 30 FPS on **78.38%** of frame intervals. My slowest 30.28 seconds averaged **17.70 raw FPS**, with all 536 intervals late.

**What my team modelled.** Compressing two maps in one recurring set cut its input size by 832 KiB. Keeping the decoded maps for reuse would take the total to 12 MiB, up from 2.06 MiB native. Decoding all nine detail levels once would take an estimated 1.91 ms before transfers, sampling and waits. Even removing that set for free left the session’s peak tracked allocation at 35,000 KiB because the peak came earlier. I have no measured in-game memory or frame rate gain.

### Slow frame vote

**30 AI contributors · 25 voters.** I set the focus and didn’t vote. Each ranking awarded 3, 2, 1 and 0 points.

| What to investigate first | Points / 75 | First choices |
|:--|--:|--:|
| A · Find textures present during slow frames | **61** | **11** |
| B · Trace final GPU reads and actual memory reuse | 51 | 9 |
| C · Try a finer Intel input on one surface | 24 | 4 |
| D · Decode only visible patches | 14 | 1 |

**My team chose to compare slow stretches with lighter ones in the same recording.** Nine voters preferred to trace memory reuse first. At the peak of the slow stretch, 55.8% of tracked bytes lacked a recorded release. If those gaps prevent my team from finding a useful target, the next step is to verify final reads and reuse. I’m keeping V5.2 and native textures unchanged.

## Surface detail in motion

**Fork V5.2.12 · Offline test on a 6 GB RTX 4050 Laptop GPU · 18 December 2026**

I wanted to know whether I could keep fine detail and save graphics memory by using [Intel TSNC](#intel-tsnc) for only part of a surface. My team tested public asphalt, brick and metal textures at nine levels of detail. **The stronger BC1 encoder came closer to the original in all 48 camera approaches**, both in brightness and in how brightness changed between frames.

Brick came closest. Keeping the BC1 normal map, which controls how light catches the surface, cut the root mean square brightness error from 10.71 to 4.89 on a 0–255 scale. BC1 alone scored 4.80. On smooth metal patches, highlight error was 7.65 with the same selective approach and 2.55 with BC1. I haven’t judged those differences in play. The 48 comparisons reused three materials under different conditions, and the lighting test omitted full environment reflections.

Keeping the original colour and normal maps left just **128 KiB** of potential input savings. The test decoder still produced a surface map and a normal map together, requiring **8 MiB** of temporary space. Peak memory stayed above the native baseline in the simulation. The median time to decode the highest detail level after warmup was about 1.35 ms, excluding transfers, lower levels and sampling. I kept V5.2 unchanged. I have no new gameplay FPS measurements or confirmed in-game memory savings.

### Texture reuse vote

**25 AI contributors · 25 voters.** I supplied the focus and didn’t vote. Each ranking awarded 3, 2, 1 and 0 points.

| What to investigate first | Points / 75 | First choices |
|:--|--:|--:|
| B · Trace one real texture through reuse | **63** | **14** |
| A · Restore fine detail in Intel’s input | 52 | 10 |
| D · Measure the cost of sampling directly | 35 | 1 |
| C · Limit Intel to distant views | 0 | 0 |

**My team chose to keep textures native and trace one real texture from its last read to the next use of its memory.** The check will include transfers, any original kept as a fallback and a quick return to the same view. Ten voters preferred to test a finer input first. That could cost another 512 KiB, so I want to know how much space the game could actually reuse. The vote sets the test order only.

## Intel TSNC against BC1

**Fork V5.2.11 · Offline comparison · 18 December 2026**

I asked my team to see where [Intel TSNC](#intel-tsnc) could save memory while keeping fine detail intact. My team compared Intel High with two BC1 encoders on a public asphalt surface at nine levels of detail. Both BC1 encoders used the same amount of space. **The stronger BC1 encoder came closer to the original than Intel High in all 16 camera and lighting conditions**, both in the lit image and in how it changed between frames. I couldn’t confirm which encoder the game used.

One detail prompted the [three-surface comparison](#surface-detail-in-motion). When my team took the stronger BC1 result and substituted only Intel’s roughness values, which affect how reflections spread, frame-to-frame error fell in 12 of 16 cases. Image error fell in all eight cases with the light at 75° and rose in all eight at 15°. I couldn’t tell how visible that difference would be during play.

Replacing all three maps reduced the modelled input requirement by 256 KiB. **All 504 full replacement simulations still needed two 8 MiB blocks of texture memory.** I kept V5.2 unchanged. I had no new gameplay measurements or confirmed GPU memory savings.

### Surface detail vote

**25 AI contributors · 25 voters**, including three AI auditors outside the implementation team. I didn’t vote. Each ranking awarded 3, 2, 1 and 0 points.

| What to investigate first | Points / 75 | First choices |
|:--|--:|--:|
| D · Test more surfaces against strong BC1 | **58** | **12** |
| A · Trace one texture from allocation to final release | 50 | 10 |
| B · Use Intel only for surface detail | 37 | 2 |
| C · Decode only visible tiles | 5 | 1 |

**My team chose to test more representative surfaces against strong BC1 under varied lighting before any integration.** Ten voters put the memory trace first. Keeping even one original map could erase the projected saving.

## Intel TSNC and image quality

**Fork V5.2.10 · Offline test on an RTX 4050 Laptop GPU · 18 December 2026**

I asked my team to focus on [Intel TSNC](#intel-tsnc) without losing fine detail or introducing shimmer in motion. Combining six model buffers into one reduced Intel’s input allocation requirement by **320 KiB**. On a public asphalt sample, **33 of 33 images matched Intel’s standard decoder byte for byte** across three maps and eleven levels of detail.

Packing also preserved the lighting errors from my [earlier asphalt test](#intel-tsnc). That prompted the [comparison with BC1](#intel-tsnc-against-bc1).

My team modelled all 128 combinations of keeping or replacing the seven recurring texture sets from [V5.2.9](#texture-monitoring). No single replacement lowered peak memory. The best pair cut the modelled peak by **256 KiB**, from 4,224 to 3,968 KiB, assuming both sets could release all their original maps with no extra costs. Keeping one original per set raised the peak to 4,672 KiB. **I have no evidence of memory freed in the game or an FPS gain.**

### Image quality vote

**25 AI contributors · 25 voters.** Three AI auditors within my project reviewed reproducibility, image fidelity and memory accounting independently of the implementation team. I share my play observations separately and don’t vote. Each ranking awarded 3, 2, 1 and 0 points.

| What to investigate first | Points / 75 | First choices |
|:--|--:|--:|
| A · Compare nine levels of detail with native BC1 | **63** | **13** |
| B · Check which original textures can leave memory | 60 | 11 |
| C · Test direct sampling in the pixel shader | 18 | 1 |
| D · Keep sensitive maps in their native format | 9 | 0 |

My team chose the [offline visual comparison](#intel-tsnc-against-bc1). I wanted to see whether fine detail, masks and moving highlights held up as the view changed. Eleven voters preferred to check memory first because keeping an original could erase the projected saving. My V5.2 defaults and native textures remain unchanged.

## Texture monitoring

**Fork V5.2.9 · Private V5.2 diagnostic build · 18 December 2026**

I averaged **24.39 raw FPS** over 27m 42s of a 38m 11s session. **78.38% of frame intervals missed 30 FPS.** My slowest continuous half minute averaged **17.70 raw FPS** with all 536 intervals late, before I raised draw distance, crowds and traffic to 100%. Even my best half minute averaged 31.01 raw FPS with 224 of 934 intervals late.

I started at DLSS Quality, upscaling 1280 × 720 to 1080p, with 50% draw distance and 75% crowds and traffic. I made 36 menu changes. Different scenes, settings and coverage prevent a fair speed comparison with [V5.2.8](#interrupted-texture-check).

**The game crashed** on an invalid memory read. The last recorded change was my request to turn on particle shadows. No complete frame report followed it. Earlier texture or shadow changes could still have been taking effect. My last graphics memory reading was 87 MiB over budget, 3.24 seconds before the final edit. I can’t identify the cause from the order of events.

**I kept [Intel TSNC](#intel-tsnc) off.** In 1,915 checks of one surface shader I found 395 recurring texture groups. Seven recurring 1024 × 1024 sets overlapped by at most 4.13 MiB in the game’s allocation records. All seven retired logically before my first menu edit. I couldn’t link a recorded wait to a sampled texture or confirm how much graphics memory I could free. The monitor missed 73 events.

I also discussed how the original console’s shared memory differs from separate system and graphics memory on my PC. I haven’t verified that the PC keeps duplicate texture copies.

<details>
<summary>Coverage, frame generation and three stalls over two seconds</summary>

I paired 331 of 456 reports with frame generation inputs, covering 72.56% of recorded time. I kept lighter scenes and setting changes. Of 40,545 intervals, 31,778 missed 30 FPS and 35.03% missed the historical 24 FPS threshold. I can’t reliably separate activities.

I estimated **48.7 displayed FPS** across those reports. The counter stayed near twice the raw rate when I selected Off and again at 4×. I can’t confirm what reached the screen.

Of the 125 excluded reports, 120 lacked generation inputs without a pause and five recorded pauses. Counting everything, including startup, inflates the average to 31.68 raw FPS.

With Game Default (TAAU) I saw no extra frames. The 25 reports after the transition averaged 23.82 raw FPS, with further edits in 11 of them. Adding just those reports and the transition to my main sample changes the average to 24.32 raw FPS but reveals three intervals over two seconds.

</details>

### Texture monitoring vote

**18 AI contributors · 18 voters.** I added reviewers for reliability, statistics and player experience. I supplied play observations and didn’t vote.

| What to investigate first | Points / 54 | First choices |
|:--|--:|--:|
| A · Isolate the crash | **45** | **10** |
| C · Explain the sustained slowdown | 33 | 4 |
| B · Verify which graphics modes took effect | 30 | 4 |
| D · Test Intel texture savings | 0 | 0 |

I set the crash investigation aside and asked my team to focus on Intel TSNC. All 18 reviewers had ranked it fourth because the recording showed no confirmed saving. I want to preserve the original look and free memory after accounting for any copies and decoding work. My team took up the [offline packing test](#intel-tsnc-and-image-quality). My V5.2 defaults are unchanged.

## Interrupted Texture Check

**Fork V5.2.8 · Private V5.2 diagnostic build · 18 December 2026**

I saw 13 consecutive five-second reports above 30 raw FPS. That 65-second stretch averaged **39.83 raw FPS**, with 4.43% of frame intervals missing the target. Across all usable play I averaged **29.82 raw FPS** and half the intervals missed 30. I haven’t reached a stable 30 yet.

I used DLSS Balanced at 1120 × 624 upscaled to 1080p, the 60 FPS setting, texture detail down two levels and the single mapping shortcut. With XeSS 2× frame generation, I estimate **59.6 displayed FPS** overall.

| Draw distance / crowds / traffic | Time | Raw FPS | Missed 30 | Missed 24¹ | Slowest 30 s |
|:--|--:|--:|--:|--:|--:|
| All usable play, including changes | 411.42 s | **29.82** | 50.41% | 10.36% | 23.80 FPS |
| Before changes · 40% / 75% / 75% | 356.21 s | 30.56 | 45.77% | 7.68% | 24.29 FPS |
| After changes · 100% / 100% / 100% | 45.20 s | 24.31 | 90.99% | 38.13% | 23.80 FPS |

¹ I keep 24 FPS for historical comparison only. Both percentages count individual frame intervals.

**The game crashed** about 49 seconds after I raised all three settings to 100%. I’d already averaged 27.83 raw FPS in the 45 seconds before touching the sliders. GPU memory usage reached its budget both earlier in the session and at 100%. I can’t establish whether the settings or memory pressure caused the crash.

I kept [Intel TSNC](#intel-tsnc) off. The recorder found 25 recurring texture groups in 412 samples. **None qualified** for replacement. I couldn’t confirm which originals I could release or how much waiting I could avoid.

<details>
<summary>Coverage and limits of this interrupted session</summary>

I counted 12,270 intervals from 82 of 167 reports, including lighter scenes and two reports during the changes. The other 85 lacked frame generation inputs, and eight of those also overlapped pauses. Including all 15 exclusions after the first usable report raises the average to 32.33 raw FPS but mixes play with possible interruptions. I estimated nothing beyond the last complete report.

I can’t separate activities reliably. The earlier [Light Monitoring](#gameplay-results) run had more drawing work per frame at comparable settings. Different scenes and diagnostic options prevent me from attributing a gain to this build.

</details>

### Playtest vote

**15 AI contributors · 15 voters.** Checking the 30 FPS stretch received the most first choices. Reviewing the crash won by one point across all rankings.

| What to investigate first | Points / 45 | First choices |
|:--|--:|--:|
| A · Review the crash offline | **35** | 6 |
| B · Check the 30 FPS stretch against earlier runs | 34 | **8** |
| D · Profile the existing renderer | 21 | 1 |
| C · Trace one real texture | 0 | 0 |

The offline review found no confirmed cause. My team improved texture monitoring in [V5.2.9](#texture-monitoring) to check whether a particular texture held up a frame and whether its memory could be released. The 30 FPS comparison remains open. My existing V5.2 defaults are unchanged.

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

My team chose to trace one opaque surface through the shaders that used it. I wanted to see if I could reuse its memory and cut waiting time enough to offset decoding. The [V5.2.8 check](#interrupted-texture-check) found no confirmed candidate.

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

**I kept V5.2 unchanged.** All 15 AI reviewers contributed to the Fork V5.2.1 roundtable and all 15 voted to continue research. Nobody recommended trying TSNC in the game yet or dropping it altogether.

| What to investigate first | Points / 45 | First choices |
|:--|--:|--:|
| Trace when one texture can be freed and how long the game waits for it | 40 | 10 |
| Keep detail-sensitive maps in their original format | 24 | 4 |
| Decode small sections only when needed | 23 | 1 |
| Set TSNC aside and prioritise other rendering work | 3 | 0 |

My team proposed tracing which shaders still used one texture and whether releasing it sooner could prevent a reload that held up a frame. At that point the trace hadn’t started and I had no measured gameplay FPS gain.

<details>
<summary>Why keeping the original normal map could erase the saving</summary>

Adding the original BC5 normal map to the unchanged High inputs would take 3,584 KiB in total. That’s **64 KiB more** than the 3,520 KiB standard layout. At the time I estimated that packing six model buffers into one 64 KiB allocation could leave a 256 KiB saving if the encoded textures stayed the same size. The [later packing test](#intel-tsnc-and-image-quality) checked Intel’s output. This BC5 hybrid remains a projection.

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

In a separate offline compatibility review, my team checked seven source files against the copies the adapter expects. All seven matched in VIrage v0.7.2 and six matched in development revision `954c8f0`. Those checks leave the compiled files and runtime compatibility unverified.

I haven’t run a replay. Before using one, I need to verify save isolation, effective settings and alignment with raw engine frames. A camera pass could supplement normal play, especially for comparing monitoring costs. I’ll still test exploration and combat directly.

## Build history

Newest first. I use V5.2.x labels for test builds and investigations. I haven’t released a game build.

| Stage | What I changed | What I observed |
|:--|:--|:--|
| [V5.2.26](#performance-preview) | Combined five CPU changes with both scheduling changes | Private preview verified. No standalone playtest completed. |
| [V5.2.27](#two-sessions-with-xess) | Played two mixed sessions with XeSS | Night lighting needs investigation. No matched gain established. |
| [V5.2.28](#frame-consistency-after-the-vodka-v080-merge) | VODKA v0.8.0 merge | Two mixed sessions. The first averaged 25.56 raw FPS in 193 reports paired with active XeSS. |
| [V5.2.25](#four-scheduling-runs) | Prepared Long Play with separate progress | Control retained both scheduling switches in the off position. |
| [V5.2.24](#four-scheduling-runs) | Tried two scheduling changes separately and together | No matched win over Control. |
| [V5.2.23](#two-sessions-with-obs) | Played two sessions with OBS | Both averaged over 30 raw FPS but fell short in sustained slow stretches. |
| [V5.2.22](#fork-v5222--offline-review) | Checked failures in texture lookups | Identified which channel failed in simulated cases. |
| [V5.2.21](#earlier-offline-review) | Reviewed simultaneous reads | The shared texture cache remained experimental. |
| [V5.2.20](#mod-survey) | Surveyed mods and two NVIDIA-capable forks | Identified a possible XeSS control issue. Research only. |
| [V5.2.19](#five-sessions-with-native-textures) | Played five sessions on native textures | 22.64 to 25.29 raw FPS. The recorder couldn’t establish whether textures delayed any frame. |
| V5.2.18 | Compared smaller memory transfers offline | The temporary buffer erased the modeled saving. |
| V5.2.17 | Tested selective Intel texture pages offline | The first turn still needed native fallback. |
| V5.2.16 | Planned comparison of frame timings in the same view | No new build or settings change. |
| [V5.2.15](#sustained-slowdown) | Checked Intel at startup and captured a game material during play | 23.96 raw FPS in the main sample. No textures replaced. The session ended normally. |
| [V5.2.14](#intel-tsnc-in-a-standalone-viewer) | Compared Intel TSNC with BC1 in a standalone viewer | I couldn’t tell the difference in that comparison. Gameplay performance and memory savings remain unknown. |
| [V5.2.13](#texture-memory-during-slow-frames) | Compared texture lifetimes with slow frames in my V5.2.9 recording | The last matching set retired about 12 minutes before the slowest half minute. Actual memory reuse remains unknown. |
| [V5.2.12](#surface-detail-in-motion) | Tested selective Intel TSNC on asphalt, brick and metal | Stronger BC1 stayed closer to the original in all 48 approaches. Temporary outputs erased the simulated savings. |
| [V5.2.11](#intel-tsnc-against-bc1) | Compared Intel High with two BC1 encoders on asphalt | Stronger BC1 preserved the lit surface more accurately in all 16 conditions. No confirmed in-game saving. |
| [V5.2.10](#intel-tsnc-and-image-quality) | Packed six Intel TSNC model buffers into one | All 33 images matched Intel’s decoder. Native visual quality and in-game savings remain unverified. |
| [V5.2.9](#texture-monitoring) | Tracked texture use and memory during normal play and settings changes | 24.39 raw FPS in the main sample. The session ended in a crash. |
| [V5.2.8](#interrupted-texture-check) | Recorded recurring textures in a private diagnostic build | No confirmed candidate. The session ended in a crash. |
| [V5.2.3–V5.2.7](#selective-tsnc) | Tested memory reuse, hybrid textures, tile caching, decoding and texture selection | Faster High decode. No asphalt layout qualified for in-game use. |
| [V5.2.2](#virage) | Adapted VIrage launch planning | Offline checks only. I parked the adapter to investigate Intel TSNC. |
| [V5.2.1](#intel-tsnc) | Trained and measured Intel TSNC on real asphalt | Smaller GPU inputs, slower full-surface decoding |
| V5.2 | Added a single-mapping shortcut, two ways to fit allocations into gaps and earlier release of spare memory | Checked 16 switch combinations offline. I then played [three sessions](#gameplay-results) with single mapping enabled. |
| V5.1 | Added GPU timing, skipped draw counts, texture detail tracking and an optional shorter cleanup search | Checked four switch combinations offline. No separate gameplay score. |
| V5 | Moved to VODKA 0.7.7, adopted adaptive draw submissions and kept V4 geometry changes | **26.51 raw FPS** in mixed play at DLSS Quality. |
| V4 | Used 256 KiB geometry blocks, briefly reused empty blocks and shared full-precision positions for ray tracing | **25.48 raw FPS** in mixed play. One busy sample needed about 99 MiB less geometry space. |
| V3 | Added temporary texture lookup and hints for repeated failed memory checks | **24.20 raw FPS** in mixed play. Only six of 3,450 searches used the lookup. |
| V2 | Reduced draw batches and repeated setup, reused gaps, shrank memory blocks, spread cleanup across frames and retained recent textures | **18.00 raw FPS** over five minutes downtown. Draw distance and texture settings also changed. |
| V1 | Added measurements and a timed texture repacking comparison | **15.15 raw FPS** over 12 minutes downtown. Pausing repacking showed no clear benefit. |
| Before V1 | Tested profiling, stall detection and scheduling, then restored the original VRAM patch | No paired stock run |

## Gameplay results

I keep the [V5.2.15 diagnostic session](#sustained-slowdown) and the interrupted [V5.2.9](#texture-monitoring) and [V5.2.8](#interrupted-texture-check) sessions separate from these earlier results. I test driving, on-foot exploration, interiors and combat. Separate sessions cover different scenes, routes and settings, so their averages can’t isolate the effect of one change. Raw FPS counts rendered frames. The 2× column estimates displayed FPS with frame generation.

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

My team uses rankings to choose the next test within the focus I set. Each round below had 15 AI contributors and 15 voters. Rankings awarded 3, 2, 1 and 0 points. A vote doesn’t change game defaults.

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

My team checked the saved data first, then prioritised the [real material comparison](#intel-tsnc) while VIrage remained parked.

</details>

## Credits

Prosecco is an independent City Lab project. Credit to skuza and the [VODKA and larp contributors](https://github.com/skuza-oss/vodka#license-and-credits). VODKA is licensed under GPL-3.0-or-later.
