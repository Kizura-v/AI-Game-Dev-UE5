# Performance, capacity and scalability

For a live problem, start with [capturing a slow frame](Optimization/Profiling.md). Use the [optimization handbook](Optimization/README.md) to choose a technique & [review the result](Optimization/Evidence.md).

## Fundamentals
Performance is the cost of producing frames and advancing game state. Scalability is the ability to maintain service targets as content, players and activity grow. Lag is ambiguous: distinguish low frame rate, frame-time spikes (hitches), input latency, network round-trip time, jitter (variation in latency), packet loss and server simulation backlog. A loading screen is not inherently a defect; it can provide a controlled transition while assets, shaders, state and network readiness are prepared.

## Budgets and measurement
FPS (Frames Per Second) targets imply frame budgets: 30 = 33.33 ms, 60 = 16.67 ms, 120 = 8.33 ms. CPU (Central Processing Unit) game/render threads and GPU (Graphics Processing Unit) may overlap; profile the critical path rather than adding their times blindly. Track median, 95th and 99th percentile frame times, hitch frequency, memory peaks, storage throughput, draw calls, active physics bodies, AI (Artificial Intelligence) updates and network bytes. Use representative packaged builds on target hardware, not editor FPS alone. Establish budgets before mass content production.

## Capacity is a design variable
Distinguish total persistent objects, loaded objects, visible objects, active simulation objects and replicated objects. Ten thousand identical static instances may cost less than hundreds of ticking, colliding, replicated actors. A room containing 100,000 items is a workload to measure, not a universal engine limit.

| Variable | Alternatives and implications |
|---|---|
| Representation | Individual actors, instanced meshes, pooled entities, aggregated counts; preserve unique state only when required |
| Update frequency | Every frame, fixed tick, staggered update, event-driven, analytical catch-up |
| Visibility | Frustum culling (outside camera), occlusion culling (hidden behind geometry), distance culling |
| Geometry | LOD (Level of Detail), HLOD (Hierarchical Level of Detail), Nanite virtualized geometry where supported |
| Physics | Simplified collision, sleeping bodies, selective simulation, collision filtering |
| Memory | Streaming, bounded caches, asset reuse, compression |
| Density | Object limits, spatial budgets, spawn caps, aggregation, graceful degradation |
| Rendering | Instancing, material consolidation, shadow budgets, scalable effects and resolution |

## Example: dense storage room
Store 100,000 fungible items as quantities in a ledger, not 100,000 actors. Represent visible piles with instanced geometry or a few meshes. Materialize individual objects when taken or interacted with. Preserve unique item identifiers and condition where required. If all items must physically interact, this is a different workload: set active-body limits or redesign the mechanic. Test dense views, simultaneous interaction, transfers, save/load and multiplayer contention.

## Horde-combat workload

For survivors-like combat, budget the peak encounter rather than average enemies per wave. Record alive, visible, simulated and colliding counts separately. Include spawn bursts, target queries, pathing, skeletal animation, shadows, hit resolution, Niagara effects and screen overdraw in the same packaged-build workload. Measure a regular dense wave and the worst boss-plus-support encounter. Set graceful density and visual-effect fallbacks while preserving attack telegraphs and combat collision.

The [Survivor-like genre guide](../Genres/Survivors-like.md) lists candidate measurements; apply the [performance feasibility gate](PerformancePlanning.md) before committing to production density. For Mass Entity and the third-party MassBattle study, see [SimulationScaling](SimulationScaling.md#mass-entity-and-massbattle-references).

## Production and verification
Profile first, identify bottleneck, change one meaningful variable, repeat identical workload, compare correctness and performance. Use Unreal Insights, stat unit, stat GPU, GPU profiling, memory reports and packaged-build captures. Test normal, peak, worst-case and sustained workloads; define hardware, resolution, player count, density, duration and acceptance thresholds. Record measured limits, headroom and degradation behavior. No universal actor or player capacity exists.

## References
[Unreal Engine documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) — consult installed-version documentation for named tools. Guidance and illustrative calculations are not runtime benchmarks.


## Performance-first feasibility gate
Apply [performance feasibility and capacity planning](PerformancePlanning.md) before committing to expensive systems, world scale or mass asset production. Define target hardware, workload counts, resource budgets, core versus negotiable features, measured risk spikes and integrated regression gates. Do not treat estimates as measured limits. Escalate budget conflicts requiring major design changes; preserve core mechanics where feasible and reallocate only the constrained resource. Overseer owns acceptance, Technical owns measurement, specialists own their costs.
