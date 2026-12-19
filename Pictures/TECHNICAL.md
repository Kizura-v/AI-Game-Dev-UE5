# Pictures technical handbook

[Category overview](README.md) · [Master terminology](../MASTERLIST.md)

Engine-independent workflows. These are reference procedures, not tested project implementations.

## Image production and evidence
Terminology: contact sheet, orthographic view, turnaround, alpha channel, vector, raster, annotation, provenance. Capture consistent viewpoints and scale; export icons with transparent backgrounds and test at final size. Record source URL, author, license and capture settings; link rather than redistribute restricted images.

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
