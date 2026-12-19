# Audio technical handbook

[Category overview](README.md) · [Master terminology](../MASTERLIST.md)

Engine-independent workflows. These are reference procedures, not tested project implementations.



## Audio

### Terminology
- **Spatial Audio** — Positions sound in three-dimensional space.
- **HRTF** — Head-related transfer function simulates directional hearing.
- **Occlusion / Obstruction** — Attenuates or filters sound blocked by geometry.
- **Reverb Zones** — Apply environmental reverberation by location.
- **Convolution Reverb** — Uses measured impulse responses to recreate acoustics.
- **Ambisonics** — Encodes directional sound fields.
- **Procedural Audio** — Generates sound algorithmically.
- **Adaptive Music** — Changes music according to gameplay.
- **Dynamic Mixing** — Adjusts audio balance during play.
- **Footstep Surface Detection** — Selects footstep sounds by contacted material.
- **Doppler Effect** — Pitch shift from relative motion.
- **Ambient Soundscapes** — Layered environmental background audio.
- **Audio Bus** — Routes groups of sounds for shared processing.
- **Sidechain Ducking** — Reduces one sound group when another plays.
- **Voice Stealing** — Reclaims audio playback channels by priority.
- **Attenuation** — Changes volume with distance or environment.

### Technical how-to
Define event IDs (Identifiers), source assets and buses; normalize and loop-edit recordings; set attenuation, concurrency and priorities; drive adaptive layers from gameplay state.

### Verification and failure modes
Check clipping, loop seams, spatial cues, voice limits and mix on headphones and speakers.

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
