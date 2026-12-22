# Performance-first design and feasibility engineering

Use the [worked budget](Optimization/README.md#build-a-budget-you-can-revise) before setting targets. Carry the same workload through the [capture procedure](Optimization/Profiling.md) & [decision record](Optimization/Evidence.md) so the production gates below have comparable evidence.

## Mandatory lifecycle
Before committing to a major mechanic, world scale or art direction, establish target platforms, minimum hardware, resolution, frame rate, frame pacing, memory, storage, server tick and network budgets. Identify core mechanics that cannot be compromised and negotiable quality features. Allocate budgets by resource and critical path, not a single universal performance score. Reserve headroom for integration, bursts and future content. A feature is not accepted solely because it works in isolation.

Gate 0 — design feasibility: model expected and peak workloads, dependencies, alternative representations and unknowns. Gate 1 — risk spike: build a representative production-intent benchmark for uncertain expensive mechanics; temporary test harnesses are permitted, not throwaway product architecture. Gate 2 — integrated vertical workload: combine representative art, AI (Artificial Intelligence), physics, UI (User Interface), audio, streaming and networking. Gate 3 — production: enforce content budgets and regression checks. Gate 4 — release: verify packaged builds on minimum and recommended hardware, worst-case scenarios and sustained sessions. Reopen gates when scale or architecture changes. Overseer owns acceptance; Technical owns measurement; each specialist owns its cost.

## Cost model
For each entity type record persistent count, loaded count, visible count, active count, replicated count, update frequency, per-update work, memory per instance, shared asset memory, spawn/despawn rate, collision complexity, material/mesh diversity, screen coverage and dependencies. Estimate CPU (Central Processing Unit) work as count × frequency × measured unit cost, plus interactions, scheduling and bursts; convert to time per frame only for relevant thread and cadence. Estimate memory as shared assets + instances + transient peaks. Estimate network payload using relevant entities × update frequency × bytes per update × recipients. GPU (Graphics Processing Unit) cost depends on resolution, screen coverage, passes, shading, overdraw, geometry and hardware; do not extrapolate from actor count alone. Pairwise interactions may grow quadratically; spatial queries, batching and broad-phase filtering can reduce work. Benchmark at multiple densities; do not assume linear scaling or add overlapping CPU/GPU times.

Example: 2,000 agents × 10 updates/s × 20 microseconds measured per update = 400 ms of CPU work per second, approximately 6.67 ms per 60 FPS (Frames Per Second) frame if evenly distributed on one critical thread. If all update together, the burst is 40 ms. This is illustrative, not an engine benchmark. Staggering improves pacing but does not eliminate total work.

## Risk catalogue
| Workload | Main cost drivers | Early alternatives |
|---|---|---|
| Dense items / construction | Actors, ticking components, collision, replication, draw submission | Data records, instancing, chunked occupancy, event-driven updates |
| AI and crowds | Perception queries, pathfinding, animation, avoidance | Spatial indexing, staggered updates, simulation tiers, Mass Entity |
| Physics and destruction | Active bodies, contacts, constraints, debris | Simple collision, sleep, pooled debris, bounded active simulation |
| Lighting and materials | Shadow updates, screen coverage, shader complexity, reflections | Baked/static options where suitable, scalable lighting, material reuse |
| Vegetation | Overdraw, shadows, wind, instances, collision | Density tiers, HLOD (Hierarchical Level of Detail), simplified collision |
| Animation | Bone count, skinning, cloth, inverse kinematics | Animation budgets, reduced rigs at distance, cached poses |
| World streaming | Asset reads, decompression, activation, navigation rebuild | Prefetch, async loading, bounded activation, hysteresis |
| Procedural generation | Generation complexity, spawning, collision/nav updates | Offline generation, cached chunks, time-sliced work |
| UI and audio | Per-frame bindings, layout invalidation, voice count | Event-driven bindings, virtualization, voice limits |
| Multiplayer | Relevancy, update frequency, player clustering, persistence | Interest management, dormancy, delta updates, admission limits |

## Stutter and latency engineering
Average FPS is insufficient. Track frame-time distribution (median, 95th, 99th percentile), worst hitches, frequency above agreed thresholds, input latency and server tick backlog. Investigate shader/PSO (Pipeline State Object) compilation, synchronous asset loads, garbage collection, mass actor spawning, physics spikes, navigation rebuilds, procedural generation, texture/geometry streaming, memory pressure, paging, render-thread stalls, blocking saves and network bursts. Precache supported pipelines, warm representative content, avoid synchronous loads on critical paths, pool only where measured useful, batch or time-slice activation, bound queues, stagger periodic work and move safe work off the game thread without violating engine thread safety. Async work still consumes resources and can create completion spikes. Test cold and warm caches, traversal, teleport, combat, construction, save/load, long sessions and background activity. Profile Unreal Insights, GPU captures, memory reports, network traces and packaged builds. Measure before/after under the same conditions.

## Budget example (illustrative only)
At 60 FPS, frame budget is 16.67 ms. Example critical game-thread budget: core movement/combat 2 ms; factory/inventory 2 ms; AI 2 ms; physics 2 ms; world/streaming activation 1 ms; UI/audio/other 2 ms; engine overhead 2 ms; headroom 3.67 ms. These are allocations, not predictions. GPU and render-thread budgets are separate overlapping constraints. At 30 Hz server tick, budget 33.33 ms independently. Set actual limits from target hardware and integrated traces. If a core mechanic needs more, first reduce waste and evaluate alternative architecture, then reallocate negotiable budgets (lighting, density, simulation detail, effects) with evidence. Reducing art quality will not fix a CPU-only bottleneck unless it actually reduces CPU work.

## Feasibility record template
- Feature, owner, core/negotiable classification, target hardware and scenarios.
- Expected/peak counts and update rates; dependencies and representation alternatives.
- Estimated CPU/GPU/memory/network/storage costs, assumptions, confidence (unknown/estimated/measured), benchmark revision and test conditions.
- Budget allocation, headroom, worst-case behavior, scaling controls and failure policy.
- Decision: proceed, prototype, redesign, reduce scope or defer; rationale and required approval for major changes.
- Integrated regression thresholds, evidence, next review and responsible owner.

## Reference candidates
[Unreal Engine documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) — Unreal Insights, stat commands, profiling, PSO precaching, asset streaming and scalability. Books: Game Engine Architecture (Jason Gregory), Real-Time Rendering (Tomas Akenine-Möller et al.), Game Programming Patterns (Robert Nystrom). Validate installed-version tools and editions. No numerical example is a measured benchmark.


## Mandatory technical feasibility advisory

Before approving a project concept, major feature, scale increase or quality target, evaluate combined technical, performance, production and operational feasibility. Proactively warn the requester when requirements are likely to exceed target hardware, frame-time, memory, storage, network, server, staffing or production budgets. Do not wait for implementation failures. Do not silently reduce requested quality or scope.

Classify risk as feasible within measured envelope, conditional/high-risk, likely over budget, or insufficient evidence. State assumptions, target hardware, resolution, native versus upscaled rendering, frame-rate and pacing targets, expected and peak workload, active versus persistent entity counts, player density and confidence. Identify bottlenecks and interactions, quantify defensible costs, distinguish estimates from measured results, and never invent FPS (Frames Per Second), hardware requirements or capacity guarantees. Unknown critical costs require a representative benchmark before production approval.

Provide a concise advisory: requested outcome; risk classification; technical breakdown by CPU (Central Processing Unit), GPU (Graphics Processing Unit), memory, streaming, network/server and production; likely consequences; viable alternatives ranked by preservation of core gameplay; recommended configuration; validation requirements; decisions requiring approval. Optimize architecture first, then negotiate optional fidelity, density, scope or hardware targets. Do not reduce GPU quality to solve an unrelated CPU bottleneck. Preserve approved core mechanics where feasible. Stop mass production when unresolved feasibility risk threatens the intended outcome; continue safe research and bounded validation. Escalate major trade-offs to the requester and record the decision.

Example: a 40 × 40 km ultra-realistic 4K open world with 100,000 items, resource nodes, roaming enemies and bosses is not inherently impossible. Area is 1,600 square km; native 3840 × 2160 renders 8.29 million pixels per frame, four times 1080p. Actual cost depends on visible density, active simulation, rendering passes, assets and hardware. 100,000 persistent records differ radically from 100,000 ticking physics actors. A 60 FPS target allows 16.67 ms/frame; 30 FPS allows 33.33 ms/frame. Do not assert that even a supercomputer would achieve only 30 FPS without measurements. Recommend streamed cells, bounded local simulation, instancing, data-backed items and resource nodes, tiered AI, scalable lighting, upscaling where acceptable and representative dense-region benchmarks. Multiplayer additionally requires multi-player interest management, authoritative persistence and clustered-load testing. World area alone is not a frame-rate predictor; content production and storage may dominate. See the performance planning handbook for acceptance gates.

