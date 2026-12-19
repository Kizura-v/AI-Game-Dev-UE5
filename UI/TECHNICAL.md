# UI (User Interface) technical handbook

[Category overview](README.md) · [Master terminology](../MASTERLIST.md)

Engine-independent workflows. These are reference procedures, not tested project implementations.



## UI & Accessibility

### Terminology
- **HUD (Heads-Up Display)** — In-play information overlay.
- **Diegetic UI** — Interface presented within the game world.
- **Responsive Layout** — Adapts interface to display dimensions.
- **Safe Area** — Region protected from screen-edge clipping.
- **Focus Navigation** — Moves selection between controls without a pointer.
- **Input Remapping** — Allows users to change control bindings.
- **Color Vision Accessibility** — Communicates information without relying on color alone.
- **Screen Reader Support** — Exposes interface semantics to assistive technology.
- **Localization** — Adapts content to languages and regions.
- **Internationalization** — Designs systems to support localization.

### Technical how-to
Define information hierarchy and state bindings; build reusable controls with keyboard/controller focus; support scaling, localization and non-color status cues.

### Verification and failure modes
Test focus order, long strings, contrast, input remapping and multiple aspect ratios.

## Game Feel

### Terminology
- **Hit Stop** — Briefly pauses motion to emphasize impact.
- **Screen Shake** — Moves the view to reinforce events.
- **Camera Lag / Smoothing** — Filters camera movement.
- **Camera Look-Ahead** — Frames space in the direction of anticipated movement.
- **Coyote Time** — Allows jumping briefly after leaving a ledge.
- **Input Buffering** — Retains recent inputs until actions become valid.
- **Animation Canceling** — Interrupts animation under defined rules.
- **Juice** — Extra audiovisual feedback that reinforces interactions.
- **Haptics / Rumble** — Physical controller feedback.
- **Responsive Controls** — Minimizes delay between input and intended action.
- **Easing Curves** — Shape changes in motion or values over time.
- **Squash & Stretch** — Deforms shapes to communicate movement and impact.
- **Anticipation** — Preparatory motion before an action.
- **Follow-Through** — Continued motion after the main action.
- **Telegraphing** — Signals upcoming actions or threats.
- **Dead Zone** — Input range ignored to prevent unwanted movement.

### Technical how-to
Measure input-to-action latency; define buffering and cancellation windows; layer animation, sound and camera feedback on confirmed events; expose intensity settings.

### Verification and failure modes
Test rapid inputs, low frame rates, repeated effects and accessibility.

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
- **Perceived Latency** — Delay as experienced by a user rather than measured processing time.
- **Optimistic UI (User Interface)** — Shows an expected result before confirmation and corrects it if rejected.
- **Progressive Disclosure** — Reveals advanced information or controls only when relevant.
- **Information Scent** — Visual or textual cues indicating where an action or navigation path leads.
