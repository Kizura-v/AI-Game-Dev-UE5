# Did the change actually help?

[Optimization](README.md) · [Capture procedure](Profiling.md) · [Existing feasibility gates](../PerformancePlanning.md)

Keep one copy of this record in the game repository per decision. Link the captures through the project’s evidence store. A screenshot of a frame counter can illustrate the problem. It can’t reproduce the experiment.

## A faster version we'd reject

The next table is **invented teaching data** for one matched pair of runs. It demonstrates the review process. No game was profiled for these numbers.

An artificial intelligence (AI) assistant spread rerouting work over several frames. In the same 120-second battle a second group arrived, the player closed the gate & 80 fighters needed a route. The test requires immediate closure, a maximum route wait of 100 milliseconds (ms), 24 surviving defenders reaching the rally point, zero duplicated units, a 99th percentile frame time under 20 ms & no frames over 50 ms.

| Observation | Original | Candidate | What changed |
| --- | ---: | ---: | --- |
| Median frame time | 14.0 ms | 13.9 ms | Small difference. Repeat to establish noise. |
| 99th percentile frame time | 23.0 ms | 17.8 ms | Slow frames improved |
| Worst frame | 72 ms | 34 ms | Worst observed delay improved |
| Frames over 50 ms | 2 | 0 | Pass in this window |
| Oldest route request | 8 ms | 240 ms | Missed deadline |
| Fighters entering through the closed gate | 0 | 2 | Broken rule |
| Defenders reaching the rally point | 24 | 23 | Different outcome |
| Duplicated units | 0 | 0 | Unchanged |

**Reject this version.** Different units reached the objective, so the workloads may have diverged as well. Make closure immediately block entry. Check for stale route results before applying them. Prioritise units near the gate & measure whether requests drain before the deadline. Repeat under the same load. If the safe version still falls behind, reduce duplicate searches or revisit the route algorithm. Keep the deadline until its owner changes it.

## Compare like with like

1. **Choose limits first.** Define the normal, peak and stressed routes, warm-up, measurement window, repetitions, cache state, protected outcomes, regression tolerance & decision owner. Include a long enough run to expose rare events.
2. **Measure variation.** Repeat the unchanged build. For a starting investigation try three or more paired runs per condition, alternating original and candidate order. More repetitions may be needed. Recreate cold conditions independently. Watch device temperature & power limits.
3. **Keep each run.** Label startup, steady play & transitions separately. Record actual input, elapsed time, simulated time, work completed & frame count. Include the failed runs with explanations. Don't pool unrelated hardware, mix cold with warm, or silently drop the slowest arrival.
4. **Use frame durations.** Report the median, 95th & 99th percentiles, worst frame and hitch count per minute by threshold. To reproduce a nearest-rank percentile, sort the durations ascending & take entry `ceil(percentile / 100 × count)` counting from one. For 1,000 frames the 99th percentile is entry 990. Ten frames can still be much worse. Mark the method because tools interpolate differently.
5. **Check the other budgets.** Measure memory peak, loading deadline, input response, server step, bandwidth, queue age, visual cues & battery or thermal behaviour where applicable. Compare the highest-risk save with original and candidate. Check a small scene too.
6. **Decide on evidence.** A difference inside baseline variation is inconclusive. Repeat or improve the experiment. If an unexpected device or unrelated test fails, record whether the original fails the same way. Keep the last known-good revision & a safe rollback for any data changes.

## Copy into a project

```text
Feature / decision owner / date
Question and suspected cause
What result would disprove it?
Protected rules and player-visible cues
Allowed quality adjustments and prohibited changes
Target limits, units, reserve and tolerance

Original revision / candidate revision / only intended change
Engine build / plugins / platform / packaged configuration
Processor / graphics / driver / memory / storage / power and thermal state
Renderer / internal and output resolution / upscaling / frame generation
Quality / frame cap / display sync / input device
Server build, step rate, connection conditions and player distribution if used
Save, seed, camera, route, actions, expected events and workload counts
Warm-up, sample duration, cache preparation, run order and repeats
Trace channels, overhead check, raw evidence locations and time markers

Per run
Build / scenario / run number / frame count / elapsed and simulated time
Frame milliseconds, median / 95th / 99th / maximum / percentile method
Hitches per minute and threshold / worst event and timeline dependency
Thread and graphics timings / counts / memory peaks / ready times
Queue age / server backlog / actual traffic / control response
Completed work / output state / visual, audio, save and multiplayer checks
Unexpected failures, missing evidence and known measurement limitations

Review
Design / implementation / integration / verification / regression / polish / release
For each stage record status, revision and evidence or mark untested
Measured result versus estimate / costs shifted elsewhere / baseline variation
Decision and reason / alternatives rejected / revert path / retest trigger
Remaining risk / next experiment / owner
```

## A handoff the next session can use

> Inspect the original and candidate traces at the recorded event. Verify equal work and settings before comparing frame times. Cite the relevant timer, caller, count, time window & evidence path. State which part is observation and which part is inference. Identify the cheapest test that could disprove your explanation. Preserve protected behaviour. If a tool can't open a trace, report that limitation & use a labelled export where available. Leave unsupported performance claims open.

The [Overseer](../../Overseer-AI.md) owns the decision. One developer can fill every role. A source change proves implementation only to the extent the code exists. Integration requires it to run through the intended path. A successful timing comparison still needs gameplay, regression & shipping checks.
