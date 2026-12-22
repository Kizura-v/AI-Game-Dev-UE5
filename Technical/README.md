# Technical — specialist foundation

## Scope
Toolchain, build, networking, save/load, replication, profiling, streaming, procedural content and test automation.

## Concepts and blueprint method
Learn the field's terminology and distinguish **purpose, visible result, underlying components, interfaces and production output**. Begin with firsthand references and measured plans where relevant; build front/side/top views or equivalent functional diagrams, identify component hierarchy, movement, snap and collision constraints. Determine which internals are visible or gameplay-functional before modeling. Choose final quality/material and integration constraints before mass authoring. Separate source assets from engine imports.

## Dependencies
Read [Overseer scheduling](../Management/README.md). Work against a versioned interface. Research can run in parallel with upstream systems; final asset placement, rig-driven animations and shared-asset edits must wait on the necessary locked terrain/rig/schema contract. One writer per shared binary/map/Editor session. Respect existing authoritative inventory, save, placement and damage systems.

## Expected outputs
Schema contracts, stable ID (Identifier) and migration behavior, reproducible builds, actual frame captures and concurrency/regression tests.

## Beginner-to-production study plan
1. Define the basic vocabulary, actors, input/output states and expected gameplay consequence.
2. Inspect authoritative real-world/manual/game footage references; distinguish observation from speculation.
3. Make blueprint and component inventory with dimensions, axes and connection contracts.
4. Produce an editable original source, integrate into current game runtime and retain licenses.
5. Check obvious failure cases, scale, edge handling, camera visibility, save/load and performance.
6. Document QA (Quality Assurance) evidence and handoff to consumers. Review against end-state quality rather than a convenient placeholder.

## References and verification
[Initial source](https://dev.epicgames.com/documentation/en-us/unreal-engine/networking-overview-for-unreal-engine); [reference card](../Management/reference-cards.md). The source is a *candidate*, not a completed study.

## Terms
**Reference:** attributable source. **Blueprint:** explicit component/assembly plan. **Contract:** stable interoperability specification. **QA gate:** evidenced acceptance check. **Provenance:** source and rights metadata.

## Technical handbook
[Terminology, implementation workflows, failure modes and documentation](TECHNICAL.md).


## Performance, scalability and networking
- [Optimization handbook](Optimization/README.md) — workload estimates, profiling, technical examples & regression evidence.
- [Performance](Performance.md)
- [WorldStreaming](WorldStreaming.md)
- [NetworkingCapacity](NetworkingCapacity.md)
- [SimulationScaling](SimulationScaling.md)


## Product shipping links

- [Multiplayer shipping](../Production/Multiplayer_Shipping.md) — architecture, session design, testing and operations.
- [Publishing and platforms](../Production/Publishing_and_Platforms.md) — Steam, mobile stores, packaged builds and updates.
- [Post-launch and expansions](../Production/Postlaunch_and_Expansions.md) — patch process, monitoring, content cadence and compatibility.

## Performance-first feasibility gate
Apply [performance feasibility and capacity planning](PerformancePlanning.md) before committing to expensive systems, world scale or mass asset production. Define target hardware, workload counts, resource budgets, core versus negotiable features, measured risk spikes and integrated regression gates. Do not treat estimates as measured limits. Escalate budget conflicts requiring major design changes; preserve core mechanics where feasible and reallocate only the constrained resource. Overseer owns acceptance, Technical owns measurement, specialists own their costs.
