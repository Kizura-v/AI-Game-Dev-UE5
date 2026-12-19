# Factory technical handbook

[Category overview](README.md) · [Master terminology](../MASTERLIST.md)

Engine-independent workflows. These are reference procedures, not tested project implementations.

## Factory systems
Terminology: conveyor, splitter, merger, buffer, recipe, cycle time, throughput, backpressure, routing, reservation, inventory transaction.

Model recipes as input/output quantities and duration. Separate logical transport from visual item proxies. Reserve inputs and output capacity atomically; define blocked states, routing priority and power interruptions. For a line of serial machines, steady-state capacity cannot exceed the slowest stage. Test full buffers, cyclic routes, concurrent transfers and save/load; track resource conservation.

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
