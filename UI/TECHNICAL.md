# UI (User Interface) / UX (User Experience) technical handbook

[Category overview](README.md) · [Master terminology](../MASTERLIST.md)

Engine-independent workflows. These are reference procedures, not tested project implementations.



## UI/UX & Accessibility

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


## Expanded UX and interface terminology
### Experience design and research
- **Player Journey** — Sequence of player goals, actions, emotions and friction across a session.
- **User Flow** — Paths and decisions needed to complete a task.
- **Information Architecture** — Organization and labeling of information and navigation.
- **Mental Model** — Player expectations about how a system works.
- **Cognitive Load** — Mental effort required to understand or operate a system.
- **Discoverability** — Ease of finding available actions.
- **Signifier** — Perceptible cue communicating an available action.
- **Usability Testing** — Observing representative players completing tasks without coaching.
- **Heuristic Evaluation** — Review against established usability principles.
- **Think-Aloud Protocol** — Participants verbalize their reasoning during a test.
- **Friction** — Unnecessary effort or delay obstructing a goal.
- **FTUE (First-Time User Experience)** — Initial experience introducing controls, goals and systems.
- **Onboarding** — Progressive teaching of game mechanics through contextual practice.

### Interaction and feedback
- **Interaction Design** — Defines actions, responses, transitions and error recovery.
- **Feedback Loop** — Communicates action outcomes and subsequent opportunities.
- **Microinteraction** — Small interaction with a clear trigger, response and state.
- **Mapping** — Relationship between a control and its effect.
- **Error Prevention** — Constraints or cues that prevent invalid actions.
- **Error Recovery** — Clear route to correct or undo a mistake.
- **Empty State** — Useful presentation when no content exists.
- **Loading State** — Communicates pending work and available actions.
- **Input Modality** — Method of interaction such as touch, controller or keyboard.
- **Focus Restoration** — Returns focus to a meaningful control after closing or rebuilding a view.
- **Input Glyph** — Symbol representing the currently bound input.

### Visual interface and accessibility
- **Visual Hierarchy** — Relative prominence of information through size, contrast and position.
- **Design System** — Reusable components, tokens and interaction rules.
- **Design Token** — Named reusable visual value such as spacing or color.
- **Wireframe** — Low-detail representation of layout and structure.
- **Interactive Prototype** — Testable representation of navigation and behavior.
- **DPI (Dots Per Inch) Scaling** — Adjusts interface scale for display density or configured viewport rules.
- **Text Scaling** — Allows readable text size without clipping or loss of function.
- **Reduced Motion** — Alternative presentation limiting potentially uncomfortable motion.
- **Subtitle and Caption Design** — Readable speech and relevant sound descriptions.
- **Accessible Focus Indicator** — Visible indication of the currently selected control.
- **Fitts's Law** — Target acquisition time depends on target size and distance.
- **Hick–Hyman Law** — Decision time generally increases with choice uncertainty.

### Unreal Engine interface architecture
- **UMG (Unreal Motion Graphics)** — Unreal Engine widget authoring framework.
- **Slate** — Unreal Engine native C++ interface framework.
- **Common UI (Common User Interface)** — Unreal plugin for layered interfaces and cross-platform input routing.
- **MVVM (Model–View–ViewModel)** — Separates presentation state and commands from views and domain logic.
- **Enhanced Input** — Unreal input actions, mapping contexts, modifiers and triggers.
- **Widget Lifecycle** — Creation, activation, deactivation and destruction of interface components.
- **Invalidation** — Caches widget work until relevant properties change.
- **List Virtualization** — Creates visible list entries rather than every item at once.
- **Input Routing** — Determines which active interface or gameplay layer receives input.

## UE5 (Unreal Engine 5) implementation workflow
1. Identify player goals and representative tasks; map happy paths, cancellation, failure, reconnect and recovery. Define measurable usability criteria before implementation.
2. Wireframe information hierarchy and navigation; prototype with keyboard, controller and target touch devices where applicable. Observe uncoached players; record completion, errors, time and qualitative feedback without collecting unnecessary personal data.
3. Build reusable UMG widgets and design tokens; use Common UI where supported for screen stacks, back actions and input glyphs. Configure Enhanced Input contexts and explicit gameplay/menu input ownership. Use MVVM or equivalent event-driven presentation state; authoritative gameplay systems validate commands and own inventory, progression and transactions.
4. Model loading, empty, disabled, error and success states. Restore focus after modal dismissal; prevent duplicate submissions; reconcile optimistic updates on rejection. Avoid per-frame polling where events suffice; profile invalidation and virtualized lists.
5. Test text scaling, localization expansion, controller-only navigation, contrast, non-color cues, subtitles, reduced motion, safe areas and multiple aspect ratios. Measure input-to-feedback latency and widget cost in representative packaged builds. Retest after fixes; record observed versus untested outcomes.

## UX acceptance evidence
Record task completion rate, time on task, error/recovery rate, navigation failures, accessibility findings and participant context. Set thresholds per project; do not invent universal targets or claim accessibility compliance from automated checks alone.

## Further documentation
- [Unreal Engine documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) — search UMG, Slate, Common UI, Enhanced Input, MVVM and Unreal Insights for the installed version.
- [Nielsen Norman Group usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)
- [Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/)
