# Art technical handbook

[Category overview](README.md) · [Master terminology](../MASTERLIST.md)

Engine-independent workflows. These are reference procedures, not tested project implementations.



## Lighting

### Terminology
- **Global Illumination (GI)** — Indirect light bouncing between surfaces.
- **Real-time GI** — Updates indirect lighting during play.
- **Baked GI** — Precomputes indirect lighting for static scenes.
- **Lightmaps** — Textures storing precomputed surface lighting.
- **Light Probes** — Samples of surrounding illumination used to light moving objects.
- **Irradiance Volumes** — Spatial grids of diffuse lighting samples.
- **DDGI (Dynamic Diffuse Global Illumination)** — Updates probe-based indirect lighting using rays.
- **Radiance Cache** — Reuses sampled incoming light to reduce repeated calculations.
- **Surfel GI** — Estimates indirect light using small surface elements.
- **Voxel GI (VXGI)** — Approximates light transport using a voxel representation.
- **Screen-Space GI (SSGI)** — Estimates bounced light from visible screen data.
- **Lumen-style Hybrid GI** — Combines scene representations, screen traces and ray tracing for dynamic lighting.
- **Multi-Bounce Indirect Light** — Light reflected through multiple surfaces.
- **Color Bleeding** — Reflected light carries the color of nearby surfaces.
- **Sky Light** — Illumination from the surrounding sky.
- **Skylight Occlusion** — Reduces sky illumination where geometry blocks it.
- **Bent Normals** — Average unoccluded direction used for ambient lighting.
- **Spherical Harmonics (SH) Lighting** — Compact representation of directional lighting.
- **Image-Based Lighting (IBL)** — Uses environment imagery to illuminate materials.
- **HDRI Environment Lighting** — Uses high-dynamic-range environment images as light sources.
- **Physical Sun & Sky** — Models sunlight and atmospheric illumination together.
- **Directional Light** — Parallel light rays, typically representing sunlight.
- **Point / Spot / Rect / Area Lights** — Omnidirectional, cone-shaped, rectangular or extended light sources.
- **LTC Area Lights** — Linearly transformed cosines approximate area-light shading efficiently.
- **IES Light Profiles** — Measured angular light distribution from real fixtures.
- **Light Functions / Gobos / Cookies** — Patterns projected through a light.
- **Emissive Lighting** — Surfaces appear self-lit and may illuminate surroundings.
- **Practical Lights** — Visible fixtures within the scene.
- **Motivated Lighting** — Lighting justified by apparent scene sources.
- **Three-Point Lighting** — Key, fill and back lights shape a subject.
- **Rim Light** — Highlights a subject's outline.
- **Bounce Card / Fill Light** — Softens dark areas with reflected or supplemental illumination.
- **Light Portals** — Guide light sampling through openings in supported renderers.
- **Clustered Forward / Deferred Lighting** — Groups lights by spatial regions to limit shading work.
- **Tiled Lighting** — Assigns lights to screen tiles.
- **Many-Light Sampling** — Selects representative lights rather than evaluating every light.
- **ReSTIR** — Reuses weighted light samples across pixels and frames.
- **MegaLights-style Stochastic Lighting** — Samples many dynamic lights using randomized visibility estimates.
- **Light Leaking Prevention** — Stops indirect illumination passing through unintended barriers.
- **Physically Based Light Units** — Lux measures illuminance, lumens flux, candela intensity.
- **Kelvin Color Temperature** — Describes warm or cool light chromaticity.
- **Time-of-Day Lighting** — Changes illumination with simulated time.
- **Key Light** — Primary light shaping a subject.
- **Light Attenuation** — Reduction of light intensity with distance.
- **Inverse-Square Falloff** — Point-source illumination decreases with squared distance.

### Technical how-to
Compare baked, probe and dynamic GI against moving geometry and target hardware. Set exposure manually in a neutral test room; place key and fill lights using physical units where supported; test indirect bounce and leaks with doors open and closed. Profile static and moving views.

### Verification and failure modes
Check dark interiors, light leaks, exposure transitions and GPU (Graphics Processing Unit) cost.

## Shadows & Occlusion

### Terminology
- **Shadow Maps** — Depth textures identifying surfaces hidden from lights.
- **Cascaded Shadow Maps (CSM)** — Multiple shadow maps covering different camera distances.
- **Cascade Blending** — Smooths transitions between shadow cascades.
- **Virtual Shadow Maps** — Allocate high-resolution shadow pages where needed.
- **PCF Soft Shadows** — Filters multiple shadow comparisons to soften edges.
- **PCSS** — Percentage-closer soft shadows vary penumbra with blocker distance.
- **Contact Shadows** — Fine shadows near touching surfaces.
- **Screen-Space Shadows** — Estimate shadowing using visible depth.
- **Distance Field Shadows** — Trace distance representations of geometry.
- **Capsule Shadows** — Approximate character shadows using capsule shapes.
- **Ray-Traced Shadows** — Trace visibility between surfaces and lights.
- **Cloud Shadows** — Darken terrain beneath clouds.
- **Shadow Bias / Slope Bias** — Offsets depth comparisons to reduce self-shadow artifacts.
- **Ambient Occlusion (AO)** — Approximates blocked ambient light in crevices.
- **SSAO (Screen-Space Ambient Occlusion)** — Screen-space ambient occlusion uses visible depth.
- **HBAO+** — Horizon-based screen-space ambient occlusion implementation.
- **GTAO** — Ground-truth ambient occlusion approximation using horizon integration.
- **RTAO** — Ray-traced ambient occlusion.
- **Distance Field AO** — Estimates occlusion from distance fields.
- **Baked AO** — Stores precomputed occlusion in textures or vertices.
- **Specular Occlusion** — Reduces reflections where surroundings block incoming light.
- **Micro-Shadowing** — Approximates shadows from tiny surface features.
- **Horizon-Based Occlusion** — Estimates blocked light using surrounding geometric horizons.
- **Penumbra** — Partially shadowed region producing soft edges.
- **Shadow Acne** — False self-shadowing caused by depth precision.
- **Peter Panning** — Shadows appear detached due to excessive bias.

### Technical how-to
Choose shadow coverage and resolution by camera distance; tune bias on thin and sloped geometry; compare contact shadows and AO separately to avoid double darkening.

### Verification and failure modes
Check acne, detached shadows, cascade transitions and temporal stability.

## Reflections

### Terminology
- **SSR (Screen-Space Reflections)** — Screen-space reflections trace visible scene data.
- **Hi-Z SSR** — Accelerates SSR using hierarchical depth.
- **Reflection Probes** — Sample surrounding reflections at scene locations.
- **Reflection Captures** — Store environment imagery for approximate reflections.
- **Box-Projected / Parallax-Corrected Cubemaps** — Adjust captured reflections to local room geometry.
- **Planar Reflections** — Render mirrored views across flat surfaces.
- **Ray-Traced Reflections** — Trace reflected rays through scene geometry.
- **Hybrid Reflections (SSR + RT Fallback)** — Combine screen traces with ray-traced missing information.
- **Stochastic SSR** — Randomized screen traces approximate rough reflections.
- **Glossy Reflections** — Blurred reflections from moderately rough surfaces.
- **Fresnel** — Reflectivity changes with viewing angle.
- **Specular Highlights** — Bright reflected light from a surface.
- **Specular Anti-Aliasing** — Reduces shimmering from tiny reflective details.

### Technical how-to
Use captures for inexpensive broad reflections, screen traces for visible detail and ray or planar methods when off-screen accuracy matters. Test a roughness ramp and moving camera.

### Verification and failure modes
Check missing off-screen objects, seams, noise and cost.

## Ray Tracing & Path Tracing

### Terminology
- **Hardware Ray Tracing** — GPU acceleration for ray traversal and intersections.
- **Ray Queries / Inline Ray Tracing** — Issue ray tests directly from shader code.
- **BVH** — Bounding volume hierarchy accelerates spatial intersection searches.
- **TLAS / BLAS** — Top-level instance and bottom-level geometry acceleration structures.
- **RTGI** — Ray-traced global illumination.
- **RT Reflections** — Ray-traced reflected light.
- **RT Shadows** — Ray-traced light visibility.
- **RT Translucency** — Ray-traced transmission through transparent surfaces.
- **RT Caustics** — Concentrated reflected or refracted light patterns.
- **Path Tracing** — Samples complete light paths to approximate light transport.
- **Denoising** — Removes noise from sparsely sampled images.
- **SVGF / Temporal Denoiser** — Spatiotemporal variance-guided filtering or related history-based noise reduction.
- **NRD-style Denoising** — Real-time ray-tracing denoising using geometry and temporal information.
- **Importance Sampling** — Samples likely contributors more frequently.
- **Blue Noise Sampling** — Distributes sampling error to reduce visible patterns.
- **Monte Carlo Integration** — Estimates integrals using randomized samples.
- **Multiple Importance Sampling (MIS)** — Combines sampling strategies with weights.
- **Russian Roulette** — Probabilistically terminates paths while preserving expected energy.

### Technical how-to
Build a raster baseline; enable individual ray effects, inspect acceleration structure update costs, tune sample count and denoising. Use path tracing as an offline comparison where available.

### Verification and failure modes
Compare identical exposure and resolution; measure motion ghosting and frame time.

## Materials & Surfaces

### Terminology
- **PBR (Physically Based Rendering)** — Physically based rendering uses plausible light/material interactions.
- **Metallic / Roughness Workflow** — Describes metal behavior and reflection spread.
- **Albedo / Base Color** — Intrinsic surface color without baked illumination.
- **Normal Maps** — Alter shading direction without changing geometry.
- **Detail Normal Maps** — Add fine-scale normal variation.
- **Roughness Maps** — Control reflection sharpness across a surface.
- **Height Maps** — Encode surface elevation.
- **Parallax Occlusion Mapping (POM)** — Simulates depth by tracing through a height texture.
- **Displacement** — Moves actual surface geometry.
- **Tessellation** — Subdivides geometry into smaller primitives.
- **Micro-Displacement** — Adds very fine geometric relief.
- **Triplanar Mapping** — Projects textures from three axes.
- **Layered Materials** — Combine multiple surface material layers.
- **Material Blending** — Mixes material properties using weights or masks.
- **Vertex Color Blending** — Uses painted vertex channels as blend weights.
- **Height-Based Blending** — Uses elevation to determine material transitions.
- **Clear Coat** — Adds a secondary glossy surface layer.
- **Anisotropy** — Direction-dependent reflection, such as brushed metal.
- **Sheen** — Soft grazing-angle reflection typical of fabric.
- **Thin-Film Iridescence** — Angle-dependent colors from thin-layer interference.
- **Subsurface Scattering (SSS)** — Light enters material and exits elsewhere.
- **Screen-Space Subsurface Scattering** — Approximates scattering by filtering screen lighting.
- **Translucency** — Allows some light through a surface.
- **Two-Sided Foliage Shading** — Shades thin leaves from both sides.
- **Transmission** — Light passing through a material.
- **Multi-Scatter Energy Compensation** — Restores energy lost by single-scattering approximations.
- **GGX / Microfacet BRDF** — Models reflection from microscopic surface facets.
- **Detail Textures** — Add fine repeating surface information.
- **Texture Atlases** — Pack multiple images into one texture.
- **Trim Sheets** — Reusable strips of surface detail for many assets.
- **Tileable Textures** — Repeat seamlessly.
- **Texture Bombing / Anti-Tiling** — Breaks obvious repetition using varied samples.
- **Stochastic Texturing** — Randomizes texture sampling to conceal repetition.
- **Decals** — Overlay localized surface details.
- **Deferred Decals** — Modify material buffers during deferred rendering.
- **Mesh Decals** — Apply overlays using separate geometry.
- **Wear & Tear / Edge Wear** — Represents abrasion and damaged edges.
- **Weathering** — Environmental aging of materials.
- **Grime / Dirt Masks** — Control localized dirt buildup.
- **Curvature Maps** — Encode convex and concave surface regions.
- **Wetness / Rain Puddles** — Modify surface response and collect water.
- **Snow Accumulation** — Adds snow according to exposure and surface orientation.
- **Moss / Age Layers** — Add biological growth and aging.
- **Procedural Materials** — Generate surface properties algorithmically.
- **UV (Texture Coordinates (U and V axes)) Unwrapping** — Maps mesh surfaces to texture coordinates.
- **Texel Density** — Texture pixels per unit of surface size.
- **Channel Packing** — Stores separate masks in color channels.
- **ORM** — Occlusion, roughness and metallic packed texture.
- **Material Instance** — Reuses a shader with different parameters.
- **Alpha Masking** — Discards pixels below an opacity threshold.
- **Signed Distance Field (SDF)** — Encodes distance to a surface, with inside/outside sign.

### Technical how-to
Author base color in color space and numeric maps as linear data; unwrap or choose procedural projection; validate normals, roughness and metallic response under neutral and grazing lights; reuse parameterized shaders.

### Verification and failure modes
Check UV seams, texel density, texture memory, shader variants and material response.

## Atmosphere & Sky

### Terminology
- **Physical Sky Atmosphere** — Simulates light interacting with atmospheric gases.
- **Rayleigh Scattering** — Wavelength-dependent scattering responsible for blue skies.
- **Mie Scattering** — Scattering by larger particles, producing haze and halos.
- **Aerial Perspective** — Distant objects lose contrast and shift toward atmospheric color.
- **Height Fog** — Fog density varies with elevation.
- **Exponential Height Fog** — Density decreases exponentially with height.
- **Volumetric Fog** — Simulates light scattering through three-dimensional fog.
- **Froxel Fog** — Calculates volumetric fog in camera-aligned volume cells.
- **God Rays / Light Shafts** — Visible beams through participating media.
- **Crepuscular Rays** — Sunbeams separated by cloud or terrain shadows.
- **Volumetric Clouds** — Three-dimensional cloud density and lighting.
- **Cloud Shadows** — Ground shading caused by cloud cover.
- **Sky Dome** — Surrounding geometry representing the sky.
- **Star Field / Night Sky** — Celestial background for nighttime scenes.
- **Moonlight** — Night illumination associated with the moon.
- **Weather System** — Coordinates environmental conditions over time.
- **Rain / Snow Particles** — Simulates visible precipitation.
- **Wind System** — Shared directional airflow affecting objects and effects.
- **Dust / Haze** — Suspended particles reducing visibility.
- **Heat Shimmer** — Distorts background imagery to suggest hot air.
- **Phase Function** — Describes scattering direction probabilities.

### Technical how-to
Set sun and sky direction, tune atmospheric scattering before fog, add weather through shared parameters, and test day/night transitions with fixed and automatic exposure.

### Verification and failure modes
Check horizon continuity, indoor fog leakage, visibility and volumetric cost.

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
Establish color management and exposure, choose lens/FOV from intended framing, add effects individually, and compare still and moving footage at target resolution.

### Verification and failure modes
Check clipping, motion sickness, temporal artifacts and UI (User Interface) legibility.

## VFX (Visual Effects) & Physics

### Terminology
- **Particle Systems** — Emit and update many small effect elements.
- **GPU Particles** — Simulate particles on the GPU.
- **Niagara-style VFX** — Modular data-driven particle and effect graphs.
- **Flipbook Textures** — Texture sequences representing animated effects.
- **Soft Particles** — Fade near geometry intersections.
- **Fluid Simulation** — Models liquid or gas movement.
- **Smoke / Fire Simulation** — Models combustion-like visual flow.
- **Destruction** — Breaks or deforms objects.
- **Fracture** — Divides geometry into breakable pieces.
- **Rigid Body Physics** — Simulates non-deforming bodies.
- **Vehicle Physics** — Models propulsion, traction and suspension.
- **Soft Body** — Simulates deformable objects.
- **Debris** — Fragments generated by impacts or destruction.
- **Impact Effects** — Visual and audio feedback for collisions.
- **Screen-Space Effects** — Effects calculated from rendered image buffers.
- **Constraint** — Restricts relative motion between bodies.
- **Continuous Collision Detection (CCD)** — Detects collisions along motion paths to prevent tunneling.
- **Physics Substepping** — Runs smaller simulation steps for stability.
- **Broadphase / Narrowphase** — Finds potential collisions, then tests exact contacts.
- **Impulse** — Instantaneous change in momentum.
- **Torque** — Rotational force effect.
- **Center of Mass** — Weighted center of a body's mass.
- **Inertia Tensor** — Describes resistance to rotational acceleration.

### Technical how-to
Separate gameplay collision and damage from cosmetic particles; select fixed-step physics, collision layers and constraints; pool effects and set bounds and lifetime.

### Verification and failure modes
Test fast collisions, frame-rate variation, cleanup, overdraw and network consistency.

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
- **Light transport** — Movement of light through a scene, including reflection, absorption and scattering.
- **Reflection Fallback Hierarchy** — Ordered selection of available reflection methods when a preferred method lacks data or exceeds budget.
- **BRDF (Bidirectional Reflectance Distribution Function)** — Mathematical description of how a surface reflects incoming light toward a viewer.
- **FEM (Finite Element Method)** — Approximates deformation by dividing a body into elements and solving their interactions.
- **PBD (Position-Based Dynamics)** — Simulates motion by iteratively correcting positions to satisfy constraints.
