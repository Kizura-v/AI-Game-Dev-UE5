# AI (Artificial Intelligence) technical handbook

[Category overview](README.md) · [Master terminology](../MASTERLIST.md)

Engine-independent workflows. These are reference procedures, not tested project implementations.

## Decision architecture
Separate perception, decision, navigation and action execution. Budget updates across agents; record why a decision was selected and define recovery when its target disappears.

## AI & Navigation

### Terminology
- **Behavior Tree** — Hierarchical decision structure.
- **Blackboard** — Shared decision-making data store.
- **Utility AI** — Scores candidate actions by desirability.
- **GOAP** — Goal-oriented action planning searches for action sequences.
- **A* Pathfinding** — Searches paths using cost and heuristic estimates.
- **Flow Field** — Direction field guiding many agents toward goals.
- **Steering Behaviors** — Local movement rules such as avoidance and pursuit.
- **EQS** — Environment query system evaluates candidate locations.
- **Perception System** — Detects stimuli such as sight and sound.
- **Influence Map** — Spatial representation of threat or opportunity.

### Technical how-to
Define goals, perception and action contracts; choose FSM, utility, tree or planner by complexity; generate navigation and handle unreachable targets, timeouts and replanning.

### Verification and failure modes
Test blocked routes, competing goals, agent crowds and bounded decision cost.

### Horde and crowd decision architecture

A wave or encounter director should control composition, timing and milestone transitions; individual enemy AI should control local movement and attack state. Keep common enemies' decision loops simple and bounded. Consider shared steering or flow fields for large groups, with individual decisions for elites and bosses. Stagger noncritical perception and target selection; preserve immediate reactions for attacks and player-facing telegraphs. Test chokepoints, surround behavior, blocked paths and boss support spawns. Select crowd techniques by measured behavior and cost, not by genre convention.

For third-person games with melee-only characters, any flying enemy's AI should close into a reachable attack window and commit to a readable melee approach. All attacks made while airborne are melee-only; flying enemies do not use ranged attacks. A boss with ranged attacks must land or enter a grounded phase before firing. Validate approach paths, vertical attack range, landing/dive states and recovery windows with the shortest-reach melee kit.

See [Survivor-like / Horde-survival action roguelite](../Genres/Survivors-like.md), [Mass Entity and MassBattle references](../Technical/SimulationScaling.md#mass-entity-and-massbattle-references), and [performance planning](../Technical/PerformancePlanning.md).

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
