# Optimization from the first design decision

[Game-Dev Guide](../../Game-Dev-Guide.md) · [Technical library](../README.md) · [Performance planning](../PerformancePlanning.md)

If a player doubles the size of their base, which parts of your game do twice the work? Which do four times the work? Which should barely notice?

Start here before committing to scale. Use the [existing feasibility gates](../PerformancePlanning.md) to decide when to proceed. This handbook shows how to do the work behind those decisions in Unreal Engine 5 (UE5). The examples are illustrative. No hardware limits or measured improvements are claimed.

| What you need to do | Open |
| --- | --- |
| Price a feature before building it | [Workload & budget walkthrough](#price-the-busy-minute) |
| Catch a slow frame or a first-use hitch | [Capture & diagnosis](Profiling.md) |
| Replace repeated work without changing outcomes | [Simulation, queries & scheduling](Simulation.md) |
| Reduce draw, shading, shadow, animation, interface & sound costs | [Rendering & presentation](Presentation.md) |
| Keep movement, saves, memory & multiplayer stable at scale | [Streaming, memory & networking](Residency.md) |
| Decide whether a change can ship | [Comparison worksheet & worked review](Evidence.md) |
| Check a historical claim, engine command or trade-off | [Annotated references](References.md) |

## Price the busy minute

Here’s a fictional harbour in which the player can run two cranes, queue deliveries & track cargo while a storm rolls in. The second ship arrives at the same time a truck lane closes. This matters because queues, routing, camera effects, audio & loading all compete at once.

**Protect the player’s decision.** Keep both ships, exact cargo accounting, the visible warning, the ability to intervene & the same deadline on all supported settings. Spray density, distant rigging shadows & decorative workers can vary. If the player steers by a shadow or identifies danger by the spray, move that cue to the protected list.

**Write down the machine.** Pin the exact engine build, platform, processor, graphics card, driver, system & graphics memory, storage class, power mode, display mode, input device, resolution, internal render scale, upscaler, frame generation, quality tier, frame cap & synchronisation. Include server hardware and connection conditions when applicable. A label like “mid-range” can’t reproduce a result. Unspecified minimum hardware leaves feasibility open.

**Make three saves before decorating the whole world.** Keep the same route & actions across builds.

| Scenario | Ordinary shift | Busy shift | Deliberate stress case |
| --- | ---: | ---: | ---: |
| Boats in view | 1 | 2 | 2 |
| Trucks in yard | 40 | 160 | 320 |
| Trucks affected by closure | 5 | 80 | 320 |
| Visible loads | 120 | 600 | 1,200 |
| Conditions | Day, clear | Rain, dusk, second arrival | Same arrival during save & zone crossing |

The middle column is the intended peak here. The last tests failure behaviour. Label anything a real player can reach as supported or explicitly constrained by a design rule. Calling an attainable workload a stress test doesn't excuse a broken game.

### Find what multiplies

Suppose each truck looks at every other truck once per decision. With 40 trucks that’s 40 × 39 = 1,560 directed checks. At 160 it’s 25,440. Four times the trucks gave us over sixteen times the checks. If only trucks in the same lane can block one another, maintain ordered lane membership as trucks enter, leave & change lanes. Check intersections separately. If a truck can turn across lanes, a lane-only test is incomplete. [Build the comparison test](Simulation.md#find-nearby-targets).

Now suppose one route calculation costs an **assumed** 80 microseconds on a single thread. Eighty simultaneous requests cost 6.4 milliseconds before overhead. At a budget of 1.6 milliseconds per frame, the arithmetic suggests 20 requests per frame, four frames to drain the original queue. This assumes equal costs & no new arrivals. At 60 frames per second that’s roughly 67 milliseconds across four frame periods. Can the last truck safely wait that long? It must stop before the closed lane even if the new route takes longer.

An allocation is a spending decision. Measure the distribution of actual route costs, oldest waiting job & new requests per frame. If 25 arrive every frame and 20 finish, you're falling behind by five every frame. A smoother picture can hide a growing queue.

### Build a budget you can revise

At 60 frames per second the frame interval is 1,000 / 60 ≈ 16.67 milliseconds (ms). Here is one possible planning exercise for the busy shift. Replace every number after capture.

| Resource | Proposed ceiling | Proposed use | What to measure |
| --- | ---: | --- | --- |
| Central processing unit (CPU), game thread | 13 ms | 7 existing work + 2 simulation + 1.6 routing + 1.4 activation + 1 other | Busy spans, waits, completions & worst burst |
| CPU, rendering thread | 12 ms | 9 normal submission + 3 arrival | Visible components, material sections & submission time |
| Graphics processing unit (GPU) | 14 ms | 10 opaque scene & lighting + 2 weather + 2 final image | Whole frame plus non-overlapping pass breakdown on target |
| Optional server, 30 updates/second | 27 ms per update | 33.33 ms interval leaves about 6.33 ms reserve | Step duration, accumulated debt, correction delay |

The game thread has roughly 3.67 ms spare against the frame interval, the GPU 2.67 ms. Those reserves aren't interchangeable. Stages work on different frames concurrently. A wait can make the slowest-looking thread the victim. Inspect the chain of work that actually delays completion. Budget memory at peak overlap, storage by deadline & network by recipient using [the other resource budgets](Residency.md).

### Plan for the next two changes

| Commitment | Cheap preparation now | Evidence that justifies more work |
| --- | --- | --- |
| Larger yards | Keep cargo identity independent of the visible model. Track occupied lanes. | Query time climbs sharply with density or activation stalls |
| More vehicle types | Store clearance, turning radius & lane permissions in data. Validate routes on import. | Shared route caches need keys for different capabilities |
| New camera or weather | Save worst views and identify critical signals. | A new view exposes hidden geometry or fills the screen with translucency |
| Faster travel | Measure time from request to usable ground. | Arrival routinely beats readiness or overlapping zones exhaust memory |
| Online play, if planned | Define authority, atomic transfers & join state before production. | Crowds, reconnects or late joins exceed measured server or bandwidth targets |

Don't build every possible future system. Preserve the information that would be expensive to recover if a likely change happens. A stable cargo number is cheap. A second inventory implementation to support a hypothetical expansion has its own maintenance cost.

## Work through the existing gates

1. **Concept.** Record the protected behaviour, expected scale, peak, budget, uncertainty & alternatives. A solo developer can own all these decisions.
2. **Risk experiment.** Put one representative asset or rule under the expected load. Vary a single count at a time to reveal how costs grow. Include an easy case to expose overhead.
3. **Integrated play.** Run the busy shift with final-quality assets, real input, saving, sound & any required clients together. Capture the transition as well as steady play.
4. **Production.** Keep the route, comparison record & content checks with the game. Re-run when counts, camera, engine, assets or rules change. Give the artificial intelligence (AI) assistant a specific failed check to investigate.
5. **Release & patches.** Repeat on minimum and recommended hardware with cold starts, warm repeats, a long session & an older save. Check the shipping configuration separately. Instrumentation can change the cost.

**Decision rule.** If the protected behaviour changes, reject the change even if the timings improve. If the cost just moved, price the new cost. If the evidence is insufficient, keep the decision open & identify the smallest experiment that will settle it. Use the [review sheet](Evidence.md) for the handoff.
