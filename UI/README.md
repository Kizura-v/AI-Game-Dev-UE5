# UI (User Interface) / UX (User Experience) — specialist foundation

## Scope
Own player-facing interface and experience design: player journeys, usability research, information architecture, interaction flows, input systems, menus, HUD (Heads-Up Display), inventory, navigation, status displays, accessibility and onboarding. UX covers the whole player experience; collaborate with Gameplay, Art, Audio and Technical rather than treating UX as widget styling.

## Concepts and blueprint method
Learn the field's terminology and distinguish **purpose, visible result, underlying components, interfaces and production output**. Begin with firsthand references and measured plans where relevant; build front/side/top views or equivalent functional diagrams, identify component hierarchy, movement, snap and collision constraints. Determine which internals are visible or gameplay-functional before modeling. Choose final quality/material and integration constraints before mass authoring. Separate source assets from engine imports.

## Dependencies
Read [Overseer scheduling](../Management/README.md). Work against a versioned interface. Research can run in parallel with upstream systems; final asset placement, rig-driven animations and shared-asset edits must wait on the necessary locked terrain/rig/schema contract. One writer per shared binary/map/Editor session. Respect existing authoritative inventory, save, placement and damage systems.

## Expected outputs
Information hierarchy, action/focus graph, real view-model bindings, contrast/readability, gamepad and error/disabled state checks.

## Beginner-to-production study plan
1. Define the basic vocabulary, actors, input/output states and expected gameplay consequence.
2. Inspect authoritative real-world/manual/game footage references; distinguish observation from speculation.
3. Make blueprint and component inventory with dimensions, axes and connection contracts.
4. Produce an editable original source, integrate into current game runtime and retain licenses.
5. Check obvious failure cases, scale, edge handling, camera visibility, save/load and performance.
6. Document QA (Quality Assurance) evidence and handoff to consumers. Review against end-state quality rather than a convenient placeholder.

## References and verification
[Initial source](https://gameaccessibilityguidelines.com/basic/); [reference card](../Management/reference-cards.md). The source is a *candidate*, not a completed study.

## Terms
**Reference:** attributable source. **Blueprint:** explicit component/assembly plan. **Contract:** stable interoperability specification. **QA gate:** evidenced acceptance check. **Provenance:** source and rights metadata.

## Technical handbook
[Terminology, implementation workflows, failure modes and documentation](TECHNICAL.md).

## Production workflow
Research player goals → map journeys and task flows → define information hierarchy → wireframe → prototype → usability test → implement reusable widgets and authoritative state bindings → accessibility and regression review. Deliver journey maps, flow diagrams, component specifications, input/focus matrix, research evidence and prioritized usability findings.
