# Technical technical handbook

[Category overview](README.md) · [Master terminology](../MASTERLIST.md)

Engine-independent workflows. These are reference procedures, not tested project implementations.



## Performance

### Terminology
- **Frame Budget** — Maximum time available per frame.
- **GPU (Graphics Processing Unit) Profiling** — Measures GPU workload and timing.
- **Draw Call Batching** — Groups rendering submissions to reduce overhead.
- **Async Compute** — Overlaps suitable compute work with other GPU work.
- **Shader Caching** — Reuses compiled shader results.
- **PSO Precaching** — Prepares pipeline state objects to reduce runtime stalls.
- **Variable Rate Shading** — Varies shading frequency across image regions.
- **Overdraw Reduction** — Avoids repeatedly shading the same pixels.
- **Memory Streaming** — Manages resource residency as demand changes.
- **Bindless Rendering** — Accesses large resource arrays through indices or handles.
- **Render Graph** — Organizes rendering passes and resource dependencies.
- **CPU (Central Processing Unit)/GPU Bottleneck** — Component limiting overall frame throughput.
- **Frame Pacing** — Consistency of displayed frame intervals.
- **Shader Permutation** — Compiled variant of a shader configuration.
- **GPU Occupancy** — Utilization of available GPU execution capacity.
- **Bandwidth** — Rate of data transfer.
- **Object Pooling** — Reuses allocated objects instead of recreating them.
- **Spatial Partitioning** — Organizes objects by location for efficient queries.

### Technical how-to
Capture representative workloads on target hardware; distinguish CPU, GPU and memory bottlenecks; change one variable at a time and compare frame-time distributions.

### Verification and failure modes
Record hardware, build, settings, scene, median and tail frame times; test regressions.

## Networking

### Terminology
- **Server Authority** — Server owns authoritative gameplay state.
- **Replication** — Synchronizes state across network participants.
- **RPC (Remote Procedure Call)** — Remote procedure call invokes behavior across a network.
- **Client Prediction** — Locally estimates outcomes before confirmation.
- **Reconciliation** — Corrects predictions against authoritative state.
- **Interpolation** — Smooths movement between received snapshots.
- **Rollback** — Restores prior state and resimulates corrected inputs.
- **Lag Compensation** — Accounts for latency when evaluating actions.
- **Interest Management** — Sends only relevant state to each client.
- **Tick Rate** — Simulation updates per second.
- **Snapshot** — Captured state at a particular time.
- **Idempotency** — Repeating an operation does not duplicate its effect.

### Technical how-to
Define authority and ownership per state; validate client requests on server; replicate relevant snapshots; add prediction and reconciliation only where needed.

### Verification and failure modes
Test latency, jitter, packet loss, reconnect, duplicate requests and unauthorized commands.

## Anti-Aliasing & Upscaling

### Terminology
- **TAA (Temporal Anti-Aliasing)** — Temporal anti-aliasing combines current and historical samples.
- **TSR (Temporal Super Resolution)** — Temporal super resolution reconstructs higher-resolution imagery.
- **DLSS (Deep Learning Super Sampling)** — NVIDIA reconstruction and related rendering technologies.
- **FSR (FidelityFX Super Resolution)** — AMD upscaling and related rendering technologies.
- **XeSS** — Intel image reconstruction and related technologies.
- **MSAA (Multisample Anti-Aliasing)** — Multisample anti-aliasing samples geometric coverage.
- **FXAA (Fast Approximate Anti-Aliasing)** — Fast approximate anti-aliasing filters detected image edges.
- **SMAA** — Subpixel morphological anti-aliasing detects and blends edge patterns.
- **Temporal Reprojection** — Maps previous-frame data into current coordinates.
- **Jitter** — Offsets sampling positions between frames.
- **Motion Vectors** — Encode pixel movement between frames.
- **Dynamic Resolution** — Changes rendering resolution to meet performance targets.
- **Frame Generation** — Synthesizes intermediate displayed frames.
- **Ghosting** — Incorrect history produces trailing imagery.
- **Disocclusion** — Previously hidden surfaces become visible.

### Technical how-to
Capture native-resolution baseline; compare spatial and temporal AA and upscaling at equal output resolution; inspect motion vectors, disocclusion and transparent objects.

### Verification and failure modes
Check ghosting, shimmer, fine detail and GPU time.

## Gameplay & Systems Architecture

### Terminology
- **Core Loop** — Repeated player actions and rewards.
- **Progression Loop** — Longer-term advancement through unlocks or capabilities.
- **Emergent Gameplay** — Unscripted outcomes from interacting systems.
- **Affordance** — Perceivable indication of possible interaction.
- **Feedback Loop** — System output influences subsequent inputs.
- **Economy Sink / Source** — Removes or introduces resources.
- **Crafting Recipe / BOM** — Required inputs and quantities for production.
- **Throughput** — Output per unit time.
- **Backpressure** — Downstream capacity limits upstream production.
- **Finite State Machine (FSM)** — Defined states and transitions.
- **Entity Component System (ECS)** — Separates entity identity, data and processing.
- **Data-Oriented Design** — Organizes data for efficient access and processing.
- **Event Bus** — Routes events between decoupled systems.
- **Dependency Injection** — Supplies dependencies externally.
- **Single Source of Truth** — One authoritative representation of a fact.
- **Determinism** — Same inputs and initial state produce the same results.
- **Fixed Timestep** — Advances simulation at a consistent interval.
- **Serialization** — Converts state into a storable or transferable representation.
- **Schema Migration** — Converts older data formats to newer ones.
- **Gameplay Tags** — Hierarchical labels describing gameplay properties.
- **Data-Driven Design** — Configures behavior through data rather than hardcoded values.

### Technical how-to
Define core loop and invariants; model authoritative state and commands; separate presentation; specify schemas, event contracts and fixed-step requirements; test edge cases before integration.

### Verification and failure modes
Check invalid commands, duplicate events, resource conservation, save migration and deterministic behavior where required.

## Production & QA (Quality Assurance)

### Terminology
- **Vertical Slice** — Representative end-to-end segment at target quality.
- **Greyboxing** — Uses simple geometry to validate layout and mechanics.
- **Acceptance Criteria** — Conditions required for work to be accepted.
- **Regression Test** — Checks that existing behavior remains intact.
- **Smoke Test** — Quickly checks essential functionality.
- **Integration Test** — Verifies interacting systems.
- **CI (Continuous Integration)/CD (Continuous Delivery)** — Automated integration checks and delivery workflows.
- **Asset Pipeline** — Process from source assets to runtime-ready content.
- **Technical Debt** — Future cost caused by current implementation compromises.
- **Definition of Done** — Shared completion and verification standard.

### Technical how-to
Define deliverables, dependencies, ownership and acceptance before work; maintain versioned sources; automate repeatable checks; review integration and preserve failure evidence.

### Verification and failure modes
Require reproducible tests, change notes, known limitations and explicit verification status.

## Documentation and tools
- [Unreal Engine](https://dev.epicgames.com/documentation/en-us/unreal-engine/)
- [Godot](https://docs.godotengine.org/)
- [Unity](https://docs.unity3d.com/Manual/)
- [Blender](https://docs.blender.org/manual/en/latest/)
- [Rendering theory](https://pbr-book.org/)
- [Accessibility](https://gameaccessibilityguidelines.com/)

These are starting points, not verified studies. Record exact version, page, test environment and results before recommending an implementation.

## Deliverable documentation
Record goal, inputs, outputs, dependencies, alternatives, implementation steps, source/license, acceptance tests, observed results and unresolved limitations. Distinguish observed, inferred and untested claims. Preserve editable sources and superseded decisions.


## Additional reference concepts
- **Graceful Degradation** — Preserves essential functionality when resources or optional components fail.
- **Liveness** — Property that a desired progress event eventually occurs under stated assumptions.
- **Deadlock Freedom** — Guarantee that processes cannot become permanently blocked in a circular wait.
- **Linearizability** — Concurrent operations appear atomic and respect real-time ordering.
- **Vacuous Truth** — A logical implication is true when its premise is false; tests must exercise the premise to establish useful coverage.


## Capacity engineering handbooks
- [Optimization handbook](Optimization/README.md) — workload estimates, profiling, technical examples & regression evidence.
- [Performance](Performance.md)
- [WorldStreaming](WorldStreaming.md)
- [NetworkingCapacity](NetworkingCapacity.md)
- [SimulationScaling](SimulationScaling.md)


## Performance-first feasibility gate
Apply [performance feasibility and capacity planning](PerformancePlanning.md) before committing to expensive systems, world scale or mass asset production. Define target hardware, workload counts, resource budgets, core versus negotiable features, measured risk spikes and integrated regression gates. Do not treat estimates as measured limits. Escalate budget conflicts requiring major design changes; preserve core mechanics where feasible and reallocate only the constrained resource. Overseer owns acceptance, Technical owns measurement, specialists own their costs.
