# Management technical handbook

[Category overview](README.md) · [Master terminology](../MASTERLIST.md)

Engine-independent workflows. These are reference procedures, not tested project implementations.

## Coordination
Terminology: critical path, dependency graph, work breakdown structure, risk register, ownership, change control. Schedule independent tasks in parallel; reserve exclusive writers for shared assets; gate dependent work on accepted outputs. Track implementation, integration and verification separately.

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


## Overseer orchestration
See [Overseer](Overseer.md) for model routing, scheduling, task contracts, quality gates and governance terminology.
