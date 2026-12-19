# Models technical handbook

[Category overview](README.md) · [Master terminology](../MASTERLIST.md)

Engine-independent workflows. These are reference procedures, not tested project implementations.



## Geometry & Detail

### Terminology
- **LOD (Level of Detail)** — Level of detail reduces complexity with distance or projected size.
- **HLOD (Hierarchical Level of Detail)** — Hierarchical LOD replaces groups with simplified representations.
- **Virtual Geometry (Nanite-style)** — Streams and selects fine geometry clusters dynamically.
- **Meshlets / Cluster Culling** — Groups triangles for efficient visibility testing.
- **GPU (Graphics Processing Unit)-Driven Rendering** — GPU determines rendering work with reduced CPU (Central Processing Unit) submission.
- **Indirect Draw** — Draw arguments come from GPU-accessible buffers.
- **Instancing** — Draws many copies of shared geometry efficiently.
- **Hierarchical Instanced Meshes** — Organizes instances for grouped visibility and LOD.
- **Impostors** — Image-based substitutes for distant geometry.
- **Octahedral Impostors** — Store views across directions using octahedral mapping.
- **Billboards** — Flat geometry oriented toward a viewer or fixed axis.
- **Mesh Simplification** — Reduces polygons while preserving shape.
- **Bevel / Chamfer Edges** — Replaces sharp edges with rounded or angled faces.
- **Weighted Normals** — Weights vertex normals to improve hard-surface shading.
- **Smoothing Groups** — Define which adjacent faces share smooth shading.
- **Silhouette Detail** — Geometry affecting the visible outline.
- **Kitbashing** — Combines existing parts into new assets.
- **Modular Assets** — Reusable pieces designed to fit together.
- **Frustum Culling** — Skips objects outside the camera view.
- **Occlusion Culling** — Skips objects hidden behind others.
- **Hi-Z Occlusion** — Uses hierarchical depth for visibility tests.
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

### Technical how-to
Block out silhouette at real scale, set pivots and attachment transforms, build clean topology and collision, unwrap, create LODs (Levels of Detail) or evaluate virtual geometry, then import and inspect runtime bounds.

### Verification and failure modes
Test modular seams, collision, shading, LOD transitions and memory.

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
