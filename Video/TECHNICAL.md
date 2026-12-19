# Video technical handbook

[Category overview](README.md) · [Master terminology](../MASTERLIST.md)

Engine-independent workflows. These are reference procedures, not tested project implementations.

## Cinematic production
Terminology: storyboard, shot list, animatic, cut, match cut, keyframe, focal length, frame rate, codec. Plan shot intent and continuity; block camera and action; record clean audio and render a review proxy before final export. Check framing, cuts, audio sync and delivery format.

## Post-Processing & Camera

### Terminology
- **HDR (High Dynamic Range) Rendering** — Retains brightness beyond ordinary display range internally.
- **Tone Mapping** — Maps scene luminance to display range.
- **ACES** — Academy color-management framework; also refers to inspired tone curves.
- **Filmic Tone Curve** — Shapes contrast and highlight roll-off.
- **AgX** — View transform designed for pleasing high-dynamic-range color handling.
- **Color Grading** — Adjusts overall color and tonal relationships.
- **LUTs** — Lookup tables transform colors.
- **Auto-Exposure / Eye Adaptation** — Adjusts exposure to scene brightness.
- **EV100 Exposure** — Exposure value normalized to ISO 100.
- **Local Exposure** — Adjusts exposure across image regions.
- **Bloom** — Spreads bright light into surrounding pixels.
- **Lens Flare** — Simulates internal lens reflections.
- **Anamorphic Flare** — Elongated flare associated with anamorphic optics.
- **Depth of Field (DoF)** — Blurs objects outside the focus range.
- **Bokeh** — Appearance of out-of-focus highlights.
- **Motion Blur** — Simulates movement during exposure.
- **Per-Object Motion Blur** — Uses individual object motion.
- **Chromatic Aberration** — Simulates wavelength-dependent lens distortion.
- **Vignette** — Darkens image edges.
- **Film Grain** — Adds film-like image noise.
- **Lens Distortion** — Warps image according to lens behavior.
- **Sharpening** — Increases perceived edge detail.
- **Physical Camera (Aperture, Shutter, ISO)** — Controls optical exposure and focus behavior.
- **Cine Camera** — Camera with cinematic lens and sensor controls.
- **Focal Length / Sensor Size** — Together determine field of view.
- **Camera Shake** — Adds controlled camera motion.
- **White Balance** — Corrects illumination color cast.
- **Depth Buffer** — Stores visible surface depth.
- **G-buffer** — Stores surface attributes for deferred shading.

### Technical how-to
Establish color management and exposure, choose lens/FOV (Field of View) from intended framing, add effects individually, and compare still and moving footage at target resolution.

### Verification and failure modes
Check clipping, motion sickness, temporal artifacts and UI (User Interface) legibility.

## Animation & Characters

### Terminology
- **Skeletal Animation** — Moves skinned meshes using bones.
- **Control Rig** — Provides animation controls over a skeleton.
- **IK (Inverse Kinematics)** — Inverse kinematics solves joints from desired endpoints.
- **Full-Body IK** — Coordinates multiple body joints and targets.
- **Foot IK / Foot Placement** — Aligns feet to terrain.
- **Motion Matching** — Selects animation poses using motion queries.
- **Animation Blending** — Mixes poses or animations.
- **Blend Spaces** — Blend animations using parameters such as speed.
- **State Machines** — Manage animation states and transitions.
- **Root Motion** — Uses animation root movement to drive displacement.
- **Motion Warping** — Adjusts animation movement to reach targets.
- **Procedural Animation** — Generates motion algorithmically.
- **Additive Animation** — Layers pose differences over a base animation.
- **Ragdoll** — Simulates articulated body physics.
- **Physical Animation** — Drives simulated bodies toward animation targets.
- **Cloth Simulation** — Models fabric deformation.
- **Hair / Groom** — Represents and styles hair.
- **Strand Hair** — Renders individual hair curves.
- **Facial Animation** — Animates expressions and speech.
- **Blend Shapes / Morph Targets** — Blend between vertex shape variations.
- **Eye Shading** — Models cornea, iris and eye reflections.
- **Skin Shading** — Models skin color, reflection and scattering.
- **Secondary Motion** — Adds dependent movement such as straps or hair.
- **Retargeting** — Transfers animation between skeletons.
- **Forward Kinematics (FK)** — Calculates child transforms from joint rotations.
- **Skin Weights** — Specify bone influence on vertices.
- **Animation Notifies** — Trigger events at animation times.
- **Gait** — Repeating locomotion contact pattern.
- **Pose Search** — Finds poses matching movement requirements.

### Technical how-to
Define skeleton hierarchy and bind pose; skin and test joint limits; author clips, blend states and IK contacts; choose root motion or code-driven movement explicitly.

### Verification and failure modes
Check foot sliding, retargeting, interruption, deformation and event timing.

## Audio

### Terminology
- **Spatial Audio** — Positions sound in three-dimensional space.
- **HRTF (Head-Related Transfer Function)** — Head-related transfer function simulates directional hearing.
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


## Cinematography and cinematic delivery
- [Camera design, angles, lenses and movement](Camera.md)
- [Cinematic production, capture and runtime playback](Cinematics.md)

Prefer captured in-engine video for invariant noninteractive sequences when appropriate; retain real-time and hybrid options for dynamic content.
