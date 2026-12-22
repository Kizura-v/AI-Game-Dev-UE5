# Getting there before the player does

[Optimization](README.md) · [World streaming](../WorldStreaming.md) · [Networking capacity](../NetworkingCapacity.md) · [Tool references](References.md#loading--multiplayer)

A truck can be on time according to the schedule & still fall through the pier because collision arrived late. Give every streamed area a definition of **ready**. For this harbour it includes solid ground, the correct road closures, active routes, restored cargo, usable controls & enough visual information to drive.

## Work backwards from arrival

Record the time from requesting a region to meeting that definition. Mark request, read, decompression, object creation, component registration, collision, navigation, graphics upload & first usable frame. Some stages overlap. Measure the end-to-end interval directly.

Consider a hypothetical approach to a new area.

- Maximum approach speed is 40 metres per second.
- The measured quantity we need is the 99th percentile of request-to-ready time. Suppose it’s 1.8 seconds.
- Allow 0.2 seconds for a delayed request check & 0.5 seconds of reserve.
- Start with `40 × (1.8 + 0.2 + 0.5) = 100 metres` of lead **before the point of first need**.

If the player sees the pier 150 metres before reaching it, visual readiness may need a request 250 metres out. Test camera cuts, a downhill shortcut & an immediate reversal. Distance along a road can differ from distance to a cell edge. A percentile still admits misses. Keep the old ground valid or hold entry at a safe transition until mandatory state is ready.

At 80 metres per second the same timing suggests 200 metres. Doubling a circular loading radius can roughly quadruple covered area at uniform density. More simultaneous reads can lengthen readiness again. Try a directional look-ahead plus a smaller safety region, then test sharp turns & reverse travel.

### Separate loading from activation

In Unreal Engine 5 (UE5), World Partition can load cells around streaming sources. A teleport has no travel time. Place a temporary source at the destination, request the required state, check streaming completion & game-specific readiness, transfer the player, then retire the temporary source once regular coverage takes over. Handle cancellation, late completion & a second teleport. Release superseded requests without unloading another player’s ground.

An asynchronous read can finish off the game thread & still deliver 500 registrations on one frame. Suppose registration takes 40 microseconds per component. That's 20 milliseconds in one burst. At a proposed two-millisecond allowance, 50 equal-cost registrations fit per frame. Ten frames at 60 frames per second take about 0.167 seconds. Include that delay in request-to-ready timing. Measure variable costs & individual oversized jobs. Never publish half a collision surface as ready.

Use separate enter & leave thresholds to avoid constant unloading at a boundary. Price the extra memory. Track pending count, oldest request, abandoned work & how long both zones are resident. For generated terrain, compare offline generation, stored seeds plus versioned changes & runtime work. Rebuilding with a different generator can move a saved house off its foundation.

## Budget peak memory

Memory residency means what has to stay in memory at the same time. Count shared allocations once. For one hypothetical system-memory budget in mebibytes (MiB, 1,048,576 bytes), use disjoint categories.

| At the crossing | MiB |
| --- | ---: |
| Engine, common content & persistent state | 2,400 |
| Old area, unique allocations | 920 |
| New area, unique allocations | 1,100 |
| Temporary loading buffers | 420 |
| Concurrent save snapshot | 360 |
| **Total at overlap** | **5,200** |

A project allowance of 5,120 MiB is exceeded by 80 MiB **before** any desired reserve. The new area alone would have looked fine. Try chunking temporary work or shortening overlap after confirming it’s safe. Delaying a save changes durability. Specify what happens on exit or a crash before adopting that option.

Track system memory, graphics memory & platform accounting separately. On shared-memory devices, follow the platform’s total accounting to avoid counting shared pages twice. Compressed download size, installed size, working memory & transfer bandwidth are different budgets.

### A texture estimate you can check

For a hypothetical uncompressed four-byte-per-pixel texture at 4,096 × 4,096, the largest level occupies 64 MiB. Each smaller mip, a reduced-resolution copy, has about one quarter the pixels of the previous one. A complete chain approaches 85.33 MiB. At 2,048 × 2,048 the same calculation gives about 21.33 MiB. A specific cooked texture may use block compression, padding, streaming or another format. Check the target build.

Use `stat streaming` to inspect wanted and resident mip demand & pool pressure. A pool is a budget category. It cannot tell you the whole graphics memory cost. If fine detail never appears at gameplay distance, test a lower maximum size for that group. If turning around causes repeated blurry signs, inspect demand, eviction & request latency before increasing the pool. A larger pool can take memory needed elsewhere.

### Memory climbs on every crossing

Use the [startup memory capture](Profiling.md#2-record-only-what-you-need). Travel the same route repeatedly. Compare allocations after initial warm-up, at overlap & after returning to the same settled state. Filter for allocations created during the crossing that survive the return. Group by call stack or asset, then inspect owning references, outstanding callbacks, pools & caches. Repeat after the expected cleanup point.

A pool that reaches its cap & levels out differs from a list that grows forever. Allocations freed internally may still leave memory reserved by the allocator. Check both live allocations & the platform’s process totals. Watch the peak even when nothing leaks.

## Save without freezing the dock

Take a consistent snapshot at a known simulation revision. Copy or pin only the required immutable data. Serialise safe data off-thread where the existing save system permits it. Never traverse mutable engine objects from an arbitrary worker. Commit through the project's existing durable save path, retain the last known-good version & acknowledge success only after the promised write completes.

Coalesce redundant pending autosaves only within the allowed loss window. Keep explicit save requests distinguishable. Measure snapshot time, temporary memory, write duration, queue age & main-thread completion. Interrupt a write in a disposable test profile, fill the test volume using a controlled quota, load an older save & request a second save during the first. Check cargo identity, simulation time & which revision actually survived.

## When everyone meets at the dock

Suppose 80 moving loads each produce 24 bytes of application data ten times per second for six interested clients. That’s `80 × 24 × 10 × 6 = 115,200 bytes/second` of server outbound payload. If all 40 clients crowd in, it becomes 768,000 bytes/second. Neither estimate includes packet headers, resends, initial state or compression. Verify actual traffic at the transport boundary.

- **Measure separately.** At 30 server updates per second each step has about 33.33 milliseconds. Record step duration, backlog & time to confirm an action alongside the client frame trace. Open the [network capture](Profiling.md) in Networking Insights. Select the connection, direction, packets & largest contributors. Compare a scattered group, everyone together & a late join.
- **Send the minimum correct state.** A crane on a fixed path might send a job, start time, duration & interruptions. Clients can interpolate the hook if they share the path and clock model. The server still settles pickup, cancellation & payment. Free-swinging physics may require more frequent correction.
- **Stop sending unchanged state carefully.** Dormancy lets the server skip consideration of inactive actors. For the actor replication path covered by Epic, wake or flush the owning actor **before** changing replicated properties, including component state. Check the installed replication system. Test the first change after sleep, a late join, ownership transfer & repeated wake-ups.
- **Stress correctness.** Add representative latency, variation in delay & loss. Have two clients reserve the same load while one disconnects. Retry the same request. Verify one owner, one payment, a usable recovery path & eventual agreement. Relevancy must include remote owners or observers who need updates even across unloaded areas.

If the server misses its step budget while the client draws smoothly, reducing client shadows won’t help. If the server is healthy & a client freezes on the first crane model, follow the local load timeline. Keep the evidence for both in the [same run record](Evidence.md).
