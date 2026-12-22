# Game development terminology masterlist

A shared vocabulary for developers, artists, designers and agents. Each term describes a technique or concept, not a mandatory feature. Choose techniques according to visual goals, platform and measured budgets. Engine-specific names are examples, not universal APIs.

## Lighting
- **Light transport** — Movement of light through a scene, including reflection, absorption and scattering.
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
- **HDRI (High Dynamic Range Imaging) Environment Lighting** — Uses high-dynamic-range environment images as light sources.
- **Physical Sun & Sky** — Models sunlight and atmospheric illumination together.
- **Directional Light** — Parallel light rays, typically representing sunlight.
- **Point / Spot / Rect / Area Lights** — Omnidirectional, cone-shaped, rectangular or extended light sources.
- **LTC (Linearly Transformed Cosines) Area Lights** — Linearly transformed cosines approximate area-light shading efficiently.
- **IES (Illuminating Engineering Society) Light Profiles** — Measured angular light distribution from real fixtures.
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
- **ReSTIR (Reservoir-based Spatiotemporal Importance Resampling)** — Reuses weighted light samples across pixels and frames.
- **MegaLights-style Stochastic Lighting** — Samples many dynamic lights using randomized visibility estimates.
- **Light Leaking Prevention** — Stops indirect illumination passing through unintended barriers.
- **Physically Based Light Units** — Lux measures illuminance, lumens flux, candela intensity.
- **Kelvin Color Temperature** — Describes warm or cool light chromaticity.
- **Time-of-Day Lighting** — Changes illumination with simulated time.
- **Key Light** — Primary light shaping a subject.
- **Light Attenuation** — Reduction of light intensity with distance.
- **Inverse-Square Falloff** — Point-source illumination decreases with squared distance.

## Shadows & Occlusion
- **Shadow Maps** — Depth textures identifying surfaces hidden from lights.
- **Cascaded Shadow Maps (CSM)** — Multiple shadow maps covering different camera distances.
- **Cascade Blending** — Smooths transitions between shadow cascades.
- **Virtual Shadow Maps** — Allocate high-resolution shadow pages where needed.
- **PCF (Percentage-Closer Filtering) Soft Shadows** — Filters multiple shadow comparisons to soften edges.
- **PCSS (Percentage-Closer Soft Shadows)** — Percentage-closer soft shadows vary penumbra with blocker distance.
- **Contact Shadows** — Fine shadows near touching surfaces.
- **Screen-Space Shadows** — Estimate shadowing using visible depth.
- **Distance Field Shadows** — Trace distance representations of geometry.
- **Capsule Shadows** — Approximate character shadows using capsule shapes.
- **Ray-Traced Shadows** — Trace visibility between surfaces and lights.
- **Cloud Shadows** — Darken terrain beneath clouds.
- **Shadow Bias / Slope Bias** — Offsets depth comparisons to reduce self-shadow artifacts.
- **Ambient Occlusion (AO)** — Approximates blocked ambient light in crevices.
- **SSAO (Screen-Space Ambient Occlusion)** — Screen-space ambient occlusion uses visible depth.
- **HBAO+ (Horizon-Based Ambient Occlusion Plus)** — Horizon-based screen-space ambient occlusion implementation.
- **GTAO (Ground-Truth Ambient Occlusion)** — Ground-truth ambient occlusion approximation using horizon integration.
- **RTAO (Ray-Traced Ambient Occlusion)** — Ray-traced ambient occlusion.
- **Distance Field AO** — Estimates occlusion from distance fields.
- **Baked AO** — Stores precomputed occlusion in textures or vertices.
- **Specular Occlusion** — Reduces reflections where surroundings block incoming light.
- **Micro-Shadowing** — Approximates shadows from tiny surface features.
- **Horizon-Based Occlusion** — Estimates blocked light using surrounding geometric horizons.
- **Penumbra** — Partially shadowed region producing soft edges.
- **Shadow Acne** — False self-shadowing caused by depth precision.
- **Peter Panning** — Shadows appear detached due to excessive bias.

## Reflections
- **Reflection Fallback Hierarchy** — Ordered selection of available reflection methods when a preferred method lacks data or exceeds budget.
- **BRDF (Bidirectional Reflectance Distribution Function)** — Mathematical description of how a surface reflects incoming light toward a viewer.
- **SSR (Screen-Space Reflections)** — Screen-space reflections trace visible scene data.
- **Hi-Z (Hierarchical Depth) SSR (Screen-Space Reflections)** — Accelerates SSR using hierarchical depth.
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

## Ray Tracing & Path Tracing
- **Hardware Ray Tracing** — GPU (Graphics Processing Unit) acceleration for ray traversal and intersections.
- **Ray Queries / Inline Ray Tracing** — Issue ray tests directly from shader code.
- **BVH (Bounding Volume Hierarchy)** — Bounding volume hierarchy accelerates spatial intersection searches.
- **TLAS (Top-Level Acceleration Structure) / BLAS (Bottom-Level Acceleration Structure)** — Top-level instance and bottom-level geometry acceleration structures.
- **RTGI (Ray-Traced Global Illumination)** — Ray-traced global illumination.
- **RT Reflections** — Ray-traced reflected light.
- **RT Shadows** — Ray-traced light visibility.
- **RT Translucency** — Ray-traced transmission through transparent surfaces.
- **RT Caustics** — Concentrated reflected or refracted light patterns.
- **Path Tracing** — Samples complete light paths to approximate light transport.
- **Denoising** — Removes noise from sparsely sampled images.
- **SVGF (Spatiotemporal Variance-Guided Filtering) / Temporal Denoiser** — Spatiotemporal variance-guided filtering or related history-based noise reduction.
- **NRD (NVIDIA Real-Time Denoisers)-style Denoising** — Real-time ray-tracing denoising using geometry and temporal information.
- **Importance Sampling** — Samples likely contributors more frequently.
- **Blue Noise Sampling** — Distributes sampling error to reduce visible patterns.
- **Monte Carlo Integration** — Estimates integrals using randomized samples.
- **Multiple Importance Sampling (MIS)** — Combines sampling strategies with weights.
- **Russian Roulette** — Probabilistically terminates paths while preserving expected energy.

## Materials & Surfaces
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
- **GGX (Trowbridge–Reitz microfacet distribution) / Microfacet BRDF (Bidirectional Reflectance Distribution Function)** — Models reflection from microscopic surface facets.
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
- **ORM (Occlusion, Roughness, Metallic)** — Occlusion, roughness and metallic packed texture.
- **Material Instance** — Reuses a shader with different parameters.
- **Alpha Masking** — Discards pixels below an opacity threshold.
- **Signed Distance Field (SDF)** — Encodes distance to a surface, with inside/outside sign.

## Geometry & Detail
- **LOD (Level of Detail)** — Level of detail reduces complexity with distance or projected size.
- **HLOD (Hierarchical Level of Detail)** — Hierarchical LOD replaces groups with simplified representations.
- **Virtual Geometry (Nanite-style)** — Streams and selects fine geometry clusters dynamically.
- **Meshlets / Cluster Culling** — Groups triangles for efficient visibility testing.
- **GPU-Driven Rendering** — GPU determines rendering work with reduced CPU (Central Processing Unit) submission.
- **Indirect Draw** — Draw arguments come from GPU-accessible buffers.
- **Instancing** — Draws many copies of shared geometry efficiently.
- **Hierarchical Instanced Meshes** — Organizes instances for grouped visibility and LOD.
- **Impostors** — Image-based substitutes for distant geometry.
- **Octahedral Impostors** — Store views across directions using octahedral mapping.
- **Billboards** — Flat geometry oriented toward a viewer or fixed axis.
- **Mesh Simplification** — Reduces polygons while preserving shape.
- **Bevel / Chamfer Edges** — Replaces sharp edges with rounded or angled faces.
- **Weighted Normals** — Weights vertex normals to improve hard-surface shading.
- **Marked Sharp Edge** — Edge attribute used by compatible smoothing and normal workflows to preserve a hard shading boundary without adding geometry.
- **Split Normal** — Face-corner normal that can differ across an edge to create a shading break while the mesh remains connected.
- **Smoothing Groups** — Define which adjacent faces share smooth shading.
- **Silhouette Detail** — Geometry affecting the visible outline.
- **Kitbashing** — Combines existing parts into new assets.
- **Modular Assets** — Reusable pieces designed to fit together.
- **Frustum Culling** — Skips objects outside the camera view.
- **Occlusion Culling** — Skips objects hidden behind others.
- **Hi-Z (Hierarchical Depth) Occlusion** — Uses hierarchical depth for visibility tests.
- **Distance Culling** — Removes objects beyond configured distances.
- **Streaming** — Loads and unloads resources as needed.
- **Virtual Texturing** — Loads only required texture pages.
- **Runtime Virtual Texturing** — Generates virtual texture content during runtime.
- **Mipmapping** — Uses smaller filtered texture versions at distance.
- **Texture Streaming** — Adjusts resident texture detail to demand.
- **Retopology** — Rebuilds mesh topology for cleaner production geometry.
- **Boolean Modeling** — Combines or subtracts solid shapes.
- **Collision Proxy** — Simplified geometry used for physics.
- **Socket / Pivot** — Attachment transform or object transformation origin.

## Atmosphere & Sky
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

## Water
- **FFT (Fast Fourier Transform) Ocean** — Uses frequency-domain wave synthesis for ocean surfaces.
- **Gerstner Waves** — Analytic waves with horizontal and vertical displacement.
- **Water Caustics** — Focused light patterns beneath water.
- **Underwater Fog** — Attenuates visibility below the surface.
- **Refraction** — Changes light direction across media.
- **Foam** — Represents aerated water on waves or obstacles.
- **Shoreline Waves** — Waves interacting with shallow coastal terrain.
- **Flow Maps** — Textures encoding water movement direction.
- **Depth-Based Water Color** — Changes water appearance with depth.
- **Water Reflections** — Reflects surrounding environment from water.
- **Wet Surfaces** — Alters materials to suggest moisture.
- **Ripples** — Small disturbances spreading across water.
- **Buoyancy** — Upward force from displaced fluid.
- **Shallow Water Simulation** — Models depth and horizontal water flow.

## Foliage & Nature
- **Foliage Wind Animation** — Moves plants in response to wind.
- **Vertex Wind** — Displaces plant vertices in shaders.
- **Pivot Painter** — Encodes hierarchical pivots for shader animation.
- **Grass Instancing** — Efficiently renders repeated grass meshes.
- **Grass Interaction** — Bends vegetation around moving objects.
- **Tree Impostors** — Image-based distant tree representations.
- **Foliage Translucency** — Approximates light passing through vegetation.
- **Leaf Backlighting** — Brightens leaves illuminated from behind.
- **Alpha-to-Coverage** — Converts opacity into multisample coverage.
- **Dithered LOD Transition** — Gradually swaps detail levels using pixel patterns.
- **Procedural Scattering** — Places assets algorithmically.
- **Biome Rules** — Determines ecology based on environmental conditions.
- **Ground Cover** — Low vegetation and debris covering soil.
- **Rocks & Debris Scattering** — Distributes natural surface objects.
- **Terrain Blending** — Conceals transitions between terrain and assets.
- **Landscape Layers** — Separate terrain material or editing layers.
- **Poisson Disk Sampling** — Distributes points with minimum separation.
- **Succession** — Models ecological change over time.

## Post-Processing & Camera
- **HDR (High Dynamic Range) Rendering** — Retains brightness beyond ordinary display range internally.
- **Tone Mapping** — Maps scene luminance to display range.
- **ACES (Academy Color Encoding System)** — Academy color-management framework; also refers to inspired tone curves.
- **Filmic Tone Curve** — Shapes contrast and highlight roll-off.
- **AgX** — View transform designed for pleasing high-dynamic-range color handling.
- **Color Grading** — Adjusts overall color and tonal relationships.
- **LUTs (Lookup Tables)** — Lookup tables transform colors.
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

## Anti-Aliasing & Upscaling
- **TAA (Temporal Anti-Aliasing)** — Temporal anti-aliasing combines current and historical samples.
- **TSR (Temporal Super Resolution)** — Temporal super resolution reconstructs higher-resolution imagery.
- **DLSS (Deep Learning Super Sampling)** — NVIDIA reconstruction and related rendering technologies.
- **FSR (FidelityFX Super Resolution)** — AMD upscaling and related rendering technologies.
- **XeSS** — Intel image reconstruction and related technologies.
- **MSAA (Multisample Anti-Aliasing)** — Multisample anti-aliasing samples geometric coverage.
- **FXAA (Fast Approximate Anti-Aliasing)** — Fast approximate anti-aliasing filters detected image edges.
- **SMAA** — Subpixel morphological anti-aliasing detects and blends edge patterns.
- **Temporal Reprojection** — Maps previous-frame data into current coordinates.
- **Jitter** — Offsets sampling positions between frames.
- **Motion Vectors** — Encode pixel movement between frames.
- **Dynamic Resolution** — Changes rendering resolution to meet performance targets.
- **Frame Generation** — Synthesizes intermediate displayed frames.
- **Ghosting** — Incorrect history produces trailing imagery.
- **Disocclusion** — Previously hidden surfaces become visible.

## Animation & Characters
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

## VFX (Visual Effects) & Physics
- **FEM (Finite Element Method)** — Approximates deformation by dividing a body into elements and solving their interactions.
- **PBD (Position-Based Dynamics)** — Simulates motion by iteratively correcting positions to satisfy constraints.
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

## Game Feel
- **Impact Frame** — A brief high-contrast or stylized frame emphasizing contact; provide reduced-flash alternatives.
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

## Audio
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

## World Building
- **World Partition / Streaming** — Divides large worlds into loadable regions.
- **Open World Streaming** — Loads nearby world content during traversal.
- **Procedural Content Generation (PCG)** — Generates content from rules and inputs.
- **Data Layers** — Organizes world content into independently controlled layers.
- **Level Instances** — Reuses grouped level content.
- **Landscape Sculpting** — Shapes terrain elevation.
- **Spline Tools** — Builds paths or geometry along curves.
- **Road Generation** — Constructs road networks and surfaces.
- **Set Dressing** — Places contextual decorative objects.
- **Environmental Storytelling** — Communicates history through surroundings.
- **Composition** — Arranges visual elements for clarity and interest.
- **Leading Lines** — Directs attention using visual paths.
- **Value Hierarchy** — Uses brightness contrast to establish importance.
- **Color Scripting** — Plans color progression across scenes.
- **Silhouette Readability** — Makes objects recognizable by outline.
- **Scale Reference** — Familiar objects communicate size.
- **Clutter / Props** — Small objects add context and detail.
- **Heightfield** — Terrain represented by elevation samples.
- **Hydraulic Erosion** — Simulates terrain changes caused by water.
- **Navigation Mesh (NavMesh)** — Represents traversable areas for pathfinding.
- **World Origin Rebasing** — Shifts coordinate origin to maintain precision.
- **Seed** — Input enabling repeatable procedural generation.

## Performance
- **Frame Budget** — Maximum time available per frame.
- **GPU Profiling** — Measures GPU workload and timing.
- **Draw Call Batching** — Groups rendering submissions to reduce overhead.
- **Async Compute** — Overlaps suitable compute work with other GPU work.
- **Shader Caching** — Reuses compiled shader results.
- **PSO (Pipeline State Object) Precaching** — Prepares pipeline state objects to reduce runtime stalls.
- **Variable Rate Shading** — Varies shading frequency across image regions.
- **Overdraw Reduction** — Avoids repeatedly shading the same pixels.
- **Memory Streaming** — Manages resource residency as demand changes.
- **Bindless Rendering** — Accesses large resource arrays through indices or handles.
- **Render Graph** — Organizes rendering passes and resource dependencies.
- **CPU/GPU Bottleneck** — Component limiting overall frame throughput.
- **Frame Pacing** — Consistency of displayed frame intervals.
- **Shader Permutation** — Compiled variant of a shader configuration.
- **GPU Occupancy** — Utilization of available GPU execution capacity.
- **Bandwidth** — Rate of data transfer.
- **Object Pooling** — Reuses allocated objects instead of recreating them.
- **Spatial Partitioning** — Organizes objects by location for efficient queries.

## Gameplay & Systems Architecture
- **Graceful Degradation** — Preserves essential functionality when resources or optional components fail.
- **Liveness** — Property that a desired progress event eventually occurs under stated assumptions.
- **Deadlock Freedom** — Guarantee that processes cannot become permanently blocked in a circular wait.
- **Linearizability** — Concurrent operations appear atomic and respect real-time ordering.
- **Vacuous Truth** — A logical implication is true when its premise is false; tests must exercise the premise to establish useful coverage.
- **Core Loop** — Repeated player actions and rewards.
- **Progression Loop** — Longer-term advancement through unlocks or capabilities.
- **Emergent Gameplay** — Unscripted outcomes from interacting systems.
- **Affordance** — Perceivable indication of possible interaction.
- **Feedback Loop** — System output influences subsequent inputs.
- **Economy Sink / Source** — Removes or introduces resources.
- **Crafting Recipe / BOM (Bill of Materials)** — Required inputs and quantities for production.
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

## AI (Artificial Intelligence) & Navigation
- **Behavior Tree** — Hierarchical decision structure.
- **Blackboard** — Shared decision-making data store.
- **Utility AI** — Scores candidate actions by desirability.
- **GOAP (Goal-Oriented Action Planning)** — Goal-oriented action planning searches for action sequences.
- **A* Pathfinding** — Searches paths using cost and heuristic estimates.
- **Flow Field** — Direction field guiding many agents toward goals.
- **Steering Behaviors** — Local movement rules such as avoidance and pursuit.
- **EQS (Environment Query System)** — Environment query system evaluates candidate locations.
- **Perception System** — Detects stimuli such as sight and sound.
- **Influence Map** — Spatial representation of threat or opportunity.

## Networking
- **Server Authority** — Server owns authoritative gameplay state.
- **Replication** — Synchronizes state across network participants.
- **RPC (Remote Procedure Call)** — Remote procedure call invokes behavior across a network.
- **Client Prediction** — Locally estimates outcomes before confirmation.
- **Reconciliation** — Corrects predictions against authoritative state.
- **Interpolation** — Smooths movement between received snapshots.
- **Rollback** — Restores prior state and resimulates corrected inputs.
- **Lag Compensation** — Accounts for latency when evaluating actions.
- **Interest Management** — Sends only relevant state to each client.
- **Tick Rate** — Simulation updates per second.
- **Snapshot** — Captured state at a particular time.
- **Idempotency** — Repeating an operation does not duplicate its effect.

## UI (User Interface) / UX (User Experience) & Accessibility
- **Perceived Latency** — Delay as experienced by a user rather than measured processing time.
- **Optimistic UI (User Interface)** — Shows an expected result before confirmation and corrects it if rejected.
- **Progressive Disclosure** — Reveals advanced information or controls only when relevant.
- **Information Scent** — Visual or textual cues indicating where an action or navigation path leads.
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

## Production & QA (Quality Assurance)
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
- **GDD (Game Design Document)** — Living, linked design contract for a product's experience, rules, scope and evidence.
- **Release Candidate** — Packaged build believed ready for release after final checks.
- **Hotfix** — Urgent update for a high-impact defect or security issue.
- **Patch Pipeline** — Repeatable build, test, promotion, deployment and monitoring process for updates.
- **Content Reserve** — Completed, tested post-launch content held for a planned future update.
- **Staged Rollout** — Gradual distribution of an update to a subset of users before wider release.

## Reference starting points
- [Unreal Engine documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/)
- [Godot documentation](https://docs.godotengine.org/)
- [Unity manual](https://docs.unity3d.com/Manual/)
- [Physically Based Rendering book](https://pbr-book.org/)
- [Khronos Vulkan documentation](https://docs.vulkan.org/)
- [NVIDIA developer resources](https://developer.nvidia.com/)
- [AMD GPUOpen](https://gpuopen.com/)
- [Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/)

## Maintenance
Use established terminology in task briefs, design documents and reviews. Add new terms under the appropriate heading, expand acronyms on first use where practical, distinguish generic techniques from vendor implementations, and link deeper references in the existing specialist directories. Do not treat inclusion as a project requirement. Definitions are introductory, not implementation specifications.


## Multi-agent orchestration
- **Adaptive Model Routing** — Select model and effort by uncertainty, capability, measured quality and cost.
- **Reasoning Budget** — Allocate reasoning effort according to difficulty and consequences.
- **Model Escalation** — Increase reasoning capability when uncertainty or failure warrants it.
- **Model De-escalation** — Use economical execution after requirements are resolved.
- **Reasoning Gate** — Approve technical approach before production dispatch.
- **Capability-Aware Dispatch** — Use only available model, agent and tool capabilities.
- **Context Handoff** — Transfer decisions, evidence, contracts and open risks.
- **Cost-Aware Orchestration** — Minimize resource use subject to quality constraints.
- **Dependency-Aware Scheduling** — Schedule by prerequisites.
- **Dependency DAG (Directed Acyclic Graph)** — Directed acyclic task dependency graph; resolve cycles before dispatch.
- **Critical Path** — Longest duration dependency chain determining earliest completion under assumed durations.
- **Critical Path Optimization** — Reduce completion time by addressing critical dependencies.
- **Topological Scheduling** — Execute in valid dependency order.
- **Workstream** — Coherent sequence of specialist tasks.
- **Parallel Execution** — Run independent work concurrently.
- **Concurrency Limit** — Maximum simultaneous active agents.
- **Resource Contention** — Competition for shared resources.
- **Bottleneck Resolution** — Remove constraints limiting throughput.
- **Dynamic Reprioritization** — Adjust priorities as evidence changes.
- **Backpressure** — Throttle upstream work when downstream capacity is exhausted.
- **Work-in-Progress Limit** — Bound unfinished work.
- **Specialist Agent** — Agent with a permanent domain of expertise.
- **Agent Lifecycle** — Activation, assignment, execution, review, handoff and suspension or retirement.
- **Task Decomposition** — Divide objectives into coherent executable work.
- **Task Contract** — Scope, ownership, inputs, outputs and acceptance criteria.
- **Exclusive Write Ownership** — One authorized writer per shared resource.
- **Interface Contract** — Agreed boundary between systems.
- **Context Isolation** — Supply relevant context without unrelated noise.
- **Context Continuity** — Preserve knowledge and decisions across assignments.
- **Integration Gate** — Require compatible accepted inputs before integration.
- **Knowledge Stewardship** — Maintain reusable field knowledge.
- **Closed-Loop Orchestration** — Inspect results, adjust instructions and verify outcomes.
- **Quality-First Engineering** — Build toward accepted final quality, not superficial completion.
- **Design by Contract** — Specify preconditions, postconditions and invariants.
- **Quality Gate** — Mandatory acceptance checkpoint.
- **Shift-Left QA** — Detect defects early.
- **Independent Verification** — Overseer independently validates producer output.
- **Evidence-Based Acceptance** — Accept based on demonstrable results.
- **Definition of Done (DoD)** — Required completion conditions.
- **Regression Testing** — Check existing behavior remains intact.
- **Root Cause Analysis (RCA)** — Identify underlying causes of defects.
- **Corrective and Preventive Action (CAPA)** — Correct defects and prevent recurrence.
- **Requirements Traceability** — Link requirements to implementation and verification.
- **Change Control** — Manage changes to approved designs.
- **Configuration Management** — Track versions, dependencies and baselines.
- **Continuous Improvement** — Refine workflows from observed outcomes.

See [Overseer operating contract](Management/Overseer.md) for application and local terminology distinctions.


## Genre and system vocabulary
See [genre taxonomy](Genres/README.md) and [system library](Systems/README.md) for contextual definitions and technical workflows.

- **Combat** — Hitbox, hurtbox, wind-up, active frames, recovery, poise, stagger, i-frames, parry, lock-on.
- **Vehicles** — Torque curve, gearing, slip ratio, suspension travel, sprung mass, traction, differential, buoyancy.
- **Progression** — XP, level curve, skill tree, perk, prestige, soft cap, mastery.
- **Inventory** — Stack, slot, weight, equipment, affix, durability, item instance, loot table.
- **Randomness** — PRNG (Pseudo-Random Number Generator), seed, weighted table, shuffle bag, entropy, pity, deterministic replay.
- **Economy** — Currency, faucet, sink, inflation, crafting, exchange, scarcity, price elasticity.
- **Gacha** — Banner, rarity, pull, pity, guarantee, duplicate conversion, rate disclosure.
- **Quests** — Objective, prerequisite, branch, flag, journal, quest graph, fail state.
- **Dialogue** — Dialogue node, choice, condition, localization key, bark, relationship.
- **Movement** — Acceleration, friction, coyote time, jump buffer, mantle, root motion, traversal.
- **Procedural** — PCG, seed, grammar, noise, constraint solver, chunk, room graph.
- **Survival** — Hunger, thirst, exposure, shelter, decay, gathering, crafting.
- **Construction** — Snap grid, socket, footprint, occupancy, structural support, placement preview.
- **Strategy** — Fog of war, command queue, formation, tech tree, influence map, turn order.
- **Sports** — Possession, foul, scoring, match clock, season, fixture, rating.
- **Racing** — Checkpoint, lap, racing line, sector, ghost, rubber banding.
- **Stealth** — Detection meter, line of sight, hearing, suspicion, alert state, cover.
- **Puzzle** — Constraint, state space, solvability, hint, undo, reset.
- **Multiplayer** — Authority, replication, prediction, reconciliation, RPC, relevancy, matchmaking.
- **Persistence** — Save slot, schema version, checkpoint, migration, snapshot, rollback.
- **Simulation** — Fixed timestep, state update, agent, emergent behavior, time dilation, abstraction.
- **LiveOps** — Season, event, entitlement, feature flag, telemetry, content rotation.
- **Horror** — Threat pacing, anticipation, safe zone, resource pressure, sensory cue.
- **Rhythm** — Beat grid, BPM (Beats Per Minute), latency calibration, timing window, chart, combo.
- **CardGames** — Deck, hand, draw, discard, mulligan, stack, trigger, priority.
- **Platforming** — Jump arc, moving platform, checkpoint, hazard, collectible.
- **Social** — Party, guild, presence, chat, moderation, block, report.


## Component-first modeling and asset engineering
### Component-first blueprinting
- **Assembly hierarchy** — Parent-child organization of parts.
- **Interface contract** — Dimensions, axes, attachment and clearance rules.
- **Exploded view** — Separated parts showing assembly order.
- **Datum** — Reference plane or point for measurement.
- **Tolerance** — Permitted dimensional variation.
- **Bill of materials (BOM)** — Inventory of assembly components.
- **Parametric modeling** — Geometry controlled by editable parameters.
- **Bespoke mesh** — Unique geometry not intended for interchangeable assembly.

### Anatomy and character construction
- **Anatomical landmarks** — Recognizable skeletal or surface reference points.
- **Proportion** — Relative dimensions of body regions.
- **Muscle origin and insertion** — Attachment points governing muscle action.
- **Primary forms** — Large volumes defining silhouette.
- **Edge loops** — Connected mesh edges supporting deformation.
- **Bind pose** — Reference pose used for skinning.
- **Corrective morph** — Shape adjustment compensating for deformation.
- **Welding** — Joining coincident mesh vertices.
- **Remeshing** — Rebuilding surface connectivity.

### Creature and ecology modeling
- **Comparative anatomy** — Study of structural differences across species.
- **Quadruped** — Four-limbed locomotor.
- **Digitigrade** — Locomotion supported on digits.
- **Plantigrade** — Locomotion supported on the sole.
- **Branch hierarchy** — Parent-child arrangement of plant branches.
- **Phyllotaxis** — Arrangement of leaves around a stem.
- **Allometry** — Changes in proportions with organism size.
- **Growth stages** — Distinct developmental forms.
- **Foliage cards** — Textured polygons representing leaves or clusters.

### Architecture and manufactured objects
- **Modular kit** — Interchangeable building components.
- **Grid snapping** — Alignment to fixed spatial increments.
- **Structural bay** — Repeated interval between supports.
- **Opening module** — Wall section accommodating a door or window.
- **Hard-surface modeling** — Modeling manufactured rigid forms.
- **Articulation** — Movement between connected parts.
- **Service clearance** — Space needed for access or motion.

### Physics-ready assets and ragdolls
- **Rigid body** — Non-deforming simulated object.
- **Soft body** — Deformable simulated object.
- **Physics Asset** — Unreal asset defining skeletal collision bodies and constraints.
- **Joint limit** — Allowed angular or linear movement.
- **Center of mass** — Effective balance point of a body.
- **Inertia tensor** — Resistance to rotational acceleration.
- **Convex hull** — Convex collision approximation.
- **CCD (Continuous Collision Detection)** — Collision method reducing tunneling.
- **Physical animation** — Physics bodies driven toward animation poses.
- **Self-collision** — Collision between parts of the same asset.
- **Geometry Collection** — Unreal asset representing clustered fracture pieces.


## Capacity engineering and simulation scalability
- **Simulation LOD (Level of Detail)** — varying simulation complexity by relevance.
- **Simulation virtualization** — representing entities as lightweight state instead of full actors.
- **Analytical catch-up** — computing elapsed progress without replaying every tick.
- **Interest management** — selecting state relevant to each client.
- **Hysteresis** — separate activation and deactivation thresholds to prevent oscillation.
- **Prefetch** — loading anticipated content before it is needed.
- **CCU (Concurrent Users)** — simultaneously connected users, with scope explicitly stated.
- **Frame-time budget** — time available to produce a frame at target frame rate.
- **Server tick budget** — time available for a server simulation update.
- **Soak test** — sustained workload test for stability and resource growth.
- **Admission control** — limiting new sessions to measured service capacity.
- **Sharding** — partitioning a service into separate world or population instances.
- **Graceful degradation** — preserving essential behavior under overload.

See [Performance](Technical/Performance.md), [World streaming](Technical/WorldStreaming.md), [Networking capacity](Technical/NetworkingCapacity.md) and [Simulation scaling](Technical/SimulationScaling.md).


## Cinematography and cinematic delivery
- **Pre-rendered in-engine cinematic** — engine-authored scene captured to video for playback.
- **Real-time cinematic** — authored scene rendered during gameplay.
- **Animatic** — timed storyboard preview.
- **Shot list** — planned shots with framing, timing and intent.
- **Dolly** — camera translation toward or away from subject.
- **Rack focus** — shift focus between subjects.
- **Screen direction** — consistent apparent direction across shots.
- **Movie Render Queue (MRQ)** — Unreal cinematic rendering workflow.
- **Media Framework** — Unreal media playback facilities.

See [camera terminology](Video/Camera.md) and [cinematic delivery](Video/Cinematics.md).


## Gameplay camera systems
- **Camera-relative movement** — movement axes derived from camera orientation.
- **Dead zone** — region where target movement does not move the camera.
- **Camera boom** — offset arm connecting camera to target.
- **Parallax** — apparent relative displacement from different viewpoints.
- **Cursor-centered zoom** — zoom maintaining the world point under cursor.
- **Fog of war** — visibility restriction based on gameplay knowledge.
See [Camera systems](Systems/Camera.md).


## Proactive performance engineering
- **Performance feasibility assessment** — evaluate workload and resource constraints before production.
- **Workload modeling** — estimate counts, rates, interactions and resource consumption.
- **Performance budget** — allocated resource limit for a feature or subsystem.
- **Performance headroom** — reserved capacity for bursts and integration.
- **Frame pacing** — consistency of frame delivery intervals.
- **Performance regression** — measured degradation against a comparable baseline.
- **Risk spike** — bounded experiment to resolve an uncertain technical cost.
- **Time slicing** — distribute bounded work across updates.
- **Complexity analysis** — evaluate cost growth with input size.
- **Tail frame time** — duration near the slow end of the frame distribution. A 99th percentile still leaves rarer stalls to inspect.
- **Residency** — resources held in memory at a given moment.
- **Queue age** — how long a pending request has waited. The oldest request can reveal starvation even when average throughput looks healthy.
- **Cache invalidation** — retiring a stored result when the inputs that made it valid change.

See [performance planning](Technical/PerformancePlanning.md) & the [optimization handbook](Technical/Optimization/README.md).


- **Technical feasibility advisory** — proactive warning and evidence-based alternatives when combined requirements threaten performance, production or operational budgets.
- **Feasibility envelope** — measured or explicitly estimated range of supported workloads under stated conditions.
