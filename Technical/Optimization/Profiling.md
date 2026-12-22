# Capture the hitch in Unreal Engine 5

[Optimization](README.md) · [Evidence sheet](Evidence.md) · [Epic tool references](References.md#capture-tools)

“The game lags when the second group of enemies arrives.” Is the picture late? Does a button take too long to respond? Does the enemy jump back to where the server thinks it is? Record the exact symptom first. A screen recording helps explain it. A trace, a time-ordered recording of engine work, helps explain why.

These are diagnostic examples for supported Development builds. Check commands, channels & platform support against the installed engine. An unavailable counter is unknown. Never record it as zero.

## 1. Get a repeatable arrival

Use a packaged Development build on the target machine. Save just before the arrival. Fix the route, controls, simulation seed, combat behaviour, weather, camera, display mode & settings. Record the actual number of requests, visible fighters & units reaching their destination each run. A seed alone may not reproduce the same schedule.

First run with player settings, including the frame cap. Then, if safe on the test device, run a separate diagnostic pass without the cap or vertical synchronisation, which makes presentation wait for the display. Fix internal resolution and disable automatic resolution changes for a resolution experiment. Record frame generation separately. Restore player settings for acceptance.

Type `stat unit` in the in-game console where supported. The display reports times in milliseconds (ms). Use it to choose a capture.

| Signal | Check next | Easy misread |
| --- | --- | --- |
| Frame | Overall frame time & pacing | An engine frame isn't a measurement of input-to-display delay |
| Game | Central processing unit (CPU) game thread, including gameplay & waits | A long wait for another task can look like expensive gameplay |
| Draw | CPU thread preparing rendering work | A long Draw time can reflect waiting for the next stage |
| RHIT | Render Hardware Interface thread where active, submitting graphics commands | Some configurations have no separate thread |
| GPU | Graphics processing unit rendering time | Timings may be delayed, missing or overlap CPU work |

A cap can make several values look similar. Don't add these columns. A 12 millisecond game thread & 14 millisecond GPU can work on different frames at once. Investigate what held up the next completed frame.

## 2. Record only what you need

The following are **launch arguments** to append to the packaged executable. Use one row per investigation. Start from a writable directory or replace the filenames with distinct writable absolute paths. Check space first. If the platform only supports streaming to a trace host, use its documented capture path.

| Question | Launch arguments |
| --- | --- |
| What delayed the frame? | `-trace=cpu,frame,bookmark,gpu -tracefile=arrival.utrace` |
| Was the game waiting for assets or file access? | `-trace=cpu,frame,bookmark,loadtime,file -tracefile=loading.utrace` |
| Which allocations survived the trip? | `-trace=default,memory,metadata,assetmetadata -tracefile=memory.utrace` |
| What did this connection send? | `-trace=net -NetTrace=1 -tracefile=client.utrace` |

Use a different file for the server. Memory tracing must start with the process in a packaged Development build. Trace overhead can be considerable. Don't compare a memory-instrumented build against a lightly instrumented baseline.

For the timing pass, use these **console commands** at the indicated moments.

1. Run `Trace.Status`. Confirm recording, destination & active channels. Make a short test first.
2. Before arrival, run `Trace.Bookmark BeforeArrival`. Close the console. Perform the same approach each time.
3. After control returns, run `Trace.Bookmark AfterArrival`, then `Trace.Stop`. Let the file finish writing.
4. Open the resulting `.utrace` with the matching Unreal Insights build. In Timing Insights check the Frames track, bookmarks & expected thread tracks. Narrow the selection to the event. Exclude console interaction from comparisons.

For repeated tests, place project instrumentation at the actual arrival, route request, completion & commit boundaries. Epic's [tracing guide](References.md#capture-tools) describes named CPU scopes & bookmarks. Prefer a stable scope name per operation and a counter for quantity. Creating a unique timer name for every fighter makes comparisons harder. Confirm every instrumented scope appears in a short capture.

## 3. Find the first late dependency

Select the slow frame plus several frames on either side. Compare with an ordinary arrival. Read the timeline from the delay back to the work that had to finish first.

- **Busy game thread.** Sort timers by total time & call count over equal windows. Inclusive time includes children. Exclusive time leaves them out. If a 9 ms parent contains an 8 ms search, you haven't found 17 ms of work. Use Callers to see who requested it, Callees to see where it went.
- **Waiting game thread.** Find the task, file read, graphics work or synchronisation point that releases it. Look earlier for the request. A long task on an unrelated worker may overlap the hitch without causing it. If the dependency isn't visible, add a marker or a supported task trace.
- **Heavy rendering.** Match the view and inspect GPU passes using supported GPU timing tracks or `stat gpu`. Lower only the internal render scale for a diagnostic run. At 75% per axis the base pixel count is about 56% of native. If only a few passes shrink, focus there. Geometry, shadows & fixed costs can remain. Check [presentation](Presentation.md).
- **Late response with smooth frames.** Timestamp input, local acknowledgement, server receipt, authoritative change & visible result. Use elapsed times within one clock domain or synchronise clocks. For true button-to-screen latency use an external input/display measurement. See [networking](Residency.md#when-everyone-meets-at-the-gate).

## 4. Separate first use from repeated cost

The first horn sounds & the game pauses. The second horn is fine. That tells you something changed between attempts. It doesn't tell you which cache helped.

| Hypothesis | What would support it? | Controlled next run |
| --- | --- | --- |
| Sound or enemy asset loads on demand | File or package activity leading into a blocking request | Request that asset early, confirm readiness & compare peak memory |
| First draw needs a new graphics pipeline | Compilation overlaps a blocking draw, with matching late or missed pipeline | Check pipeline precaching, then repeat the same first reveal with comparable cache state |
| Spawn finishes all at once | Registrations, construction, collision or navigation work cluster after loading | Preload unchanged assets, spread only safe registration work & measure playable readiness |
| Every closure recalculates routes | Same timer count spike in cold & warm passes | Keep the arriving group and camera. Change only which routes depend on the gate. Compare outcomes. |

A pipeline state object (PSO) describes a graphics pipeline configuration. On supported paths set `r.PSOPrecache.Validation=2` in the diagnostic configuration before startup for detailed tracking. Use `stat PSOPrecache` & logs to separate a missed configuration from one requested too late. Match the material, pass, platform & time. Inspect whether rendering waited or a component appeared late. A counter alone cannot establish the cause. Remove detailed validation for final measurements.

Label cache conditions precisely. A new process can still use warm operating-system files or a driver cache. Use a controlled test profile for first-install conditions. Never infer a fresh installation from relaunching a level.

## 5. Try to prove yourself wrong

Suppose the closure adds 80 route requests. Suppress cosmetic rain in a diagnostic pass. GPU time falls, yet the long frame remains. Restore rain. Try combining duplicate route requests with identical inputs in a second experiment. Check the route count, queue age, closed-gate collisions & surviving units. If the hitch moves to the next junction, capture that too.

Report the change in the entire play window, the affected timer & the outcome. A convincing local win can expose another limit. The [comparison worksheet](Evidence.md) gives a worked example of a change that deserves to be rejected.
