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
- **Marked Sharp Edge** — An edge attribute used by compatible smoothing and normal workflows to preserve a hard shading boundary without adding geometry.
- **Split Normal** — A face-corner normal that can differ across an edge to create a shading break while the mesh remains connected.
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

### Optional workflow: selective sharp edges

This is an asset-specific shading option, not a modeling standard. The cyan/blue lines shown in Blender Edit Mode are an editor overlay for marked edges in this workflow; their exact color depends on Blender's theme and selection state. The overlay itself is not part of the rendered model.

A marked sharp edge is a normal/shading boundary. On a smoothly shaded hard-surface mesh, it can keep adjacent planes from blending across a corner, so the lighting transition reads crisp and the object can appear more sharply defined. The mark does not add geometry, alter the silhouette, or create a bevel. It changes how compatible shading and normal workflows treat the edge.

Use it selectively when:
- a hard-surface corner should separate two planar faces under smooth shading;
- you need a specific hard boundary for a smooth-by-angle or weighted-normal workflow;
- an asset's shading or export setup needs explicit edge boundaries.

Leave edges unmarked when:
- the surface should shade continuously, such as a rounded or organic form;
- the mesh is intentionally using flat face shading already;
- a marked boundary would introduce unwanted faceting or a visible shading seam.

Do not mark every edge by default. Over-marking can make curved forms look faceted and can create harsh, distracting breaks. For a narrow highlight that physically catches light, use a small bevel/chamfer: it adds faces and changes the geometry, while a sharp mark only changes shading treatment. The two techniques can be combined on hard-surface assets, but inspect the result rather than stacking modifiers automatically.

Workflow:
1. Decide which corners should read as continuous and which should read as hard breaks.
2. Smooth the intended surfaces, then mark only the hard boundaries that need it; use the current Blender version's sharp-edge and Smooth by Angle workflow.
3. Add a restrained bevel only where the silhouette or a real edge highlight needs geometry.
4. Preview under neutral and grazing light, then check normals, bevels, normal maps and seams.
5. Export a test and inspect the mesh in the target engine. Edge attributes and smoothing data can be interpreted differently by exporters and importers.

Blender 4.1 replaced the old Auto Smooth mesh checkbox workflow with sharp-edge data and a Smooth by Angle modifier workflow. Follow documentation for the Blender version in use instead of copying steps written for the legacy checkbox.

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


## Component-first blueprinting

### Terminology
- **Assembly hierarchy** — Parent-child organization of parts.
- **Interface contract** — Dimensions, axes, attachment and clearance rules.
- **Exploded view** — Separated parts showing assembly order.
- **Datum** — Reference plane or point for measurement.
- **Tolerance** — Permitted dimensional variation.
- **Bill of materials (BOM)** — Inventory of assembly components.
- **Parametric modeling** — Geometry controlled by editable parameters.
- **Bespoke mesh** — Unique geometry not intended for interchangeable assembly.

### Technical workflow
Research orthographic views, sections, real mechanisms and scale. Establish datum, component inventory, visible and functional internals, pivots, sockets, joint travel and material boundaries. Block out the whole silhouette before detailing components. Assemble and inspect clearances, then refine. Preserve editable parts even when exporting a merged runtime mesh. Choose modularity for reuse, customization, damage or construction; choose continuous bespoke geometry for unique silhouettes, organic continuity or reduced runtime overhead. Hybrid assets are often appropriate.

### Verification
Check assembly order, fit, interference throughout movement, consistent units, naming, snap compatibility and export reproducibility.

## Anatomy and character construction

### Terminology
- **Anatomical landmarks** — Recognizable skeletal or surface reference points.
- **Proportion** — Relative dimensions of body regions.
- **Muscle origin and insertion** — Attachment points governing muscle action.
- **Primary forms** — Large volumes defining silhouette.
- **Edge loops** — Connected mesh edges supporting deformation.
- **Bind pose** — Reference pose used for skinning.
- **Corrective morph** — Shape adjustment compensating for deformation.
- **Welding** — Joining coincident mesh vertices.
- **Remeshing** — Rebuilding surface connectivity.

### Technical workflow
Study skeleton, joints, muscle masses, fat and skin. Establish whole-body proportions and gesture, then sculpt head, torso, pelvis, limbs, hands and feet as manageable components. Assemble in a shared coordinate system, correct proportions and transitions, then weld or remesh organic seams where continuous skin is required. Retopologize for deformation, unwrap, rig and weight. Keep eyes, teeth, hair, clothing and interchangeable equipment separate where useful. For modular characters use compatible skeletons, seam topology and skin weights; do not assume separate body meshes are always best for runtime.

### Verification
Test silhouette from multiple angles, joint bends, extreme poses, facial expressions, seam visibility, clipping, skin weights and material continuity.

## Creature and ecology modeling

### Terminology
- **Comparative anatomy** — Study of structural differences across species.
- **Quadruped** — Four-limbed locomotor.
- **Digitigrade** — Locomotion supported on digits.
- **Plantigrade** — Locomotion supported on the sole.
- **Branch hierarchy** — Parent-child arrangement of plant branches.
- **Phyllotaxis** — Arrangement of leaves around a stem.
- **Allometry** — Changes in proportions with organism size.
- **Growth stages** — Distinct developmental forms.
- **Foliage cards** — Textured polygons representing leaves or clusters.

### Technical workflow
Research species, habitat, skeleton or plant morphology, locomotion and growth. Build creatures from body masses, limbs, jaw, tail, wings or other appendages; adapt joints to actual anatomy rather than forcing humanoid rigs. Build trees from trunk, branch hierarchy, twigs and foliage clusters; grasses from blade or clump variants; fungi from cap and stem where applicable; rocks from geological fracture and erosion references. Produce age, seasonal and damage variants as required. Coordinate biome rules with World, not duplicate placement logic.

### Verification
Check species silhouette, scale, attachment, deformation, wind response, masked material overdraw, collision and distance representations.

## Architecture and manufactured objects

### Terminology
- **Modular kit** — Interchangeable building components.
- **Grid snapping** — Alignment to fixed spatial increments.
- **Structural bay** — Repeated interval between supports.
- **Opening module** — Wall section accommodating a door or window.
- **Hard-surface modeling** — Modeling manufactured rigid forms.
- **Articulation** — Movement between connected parts.
- **Service clearance** — Space needed for access or motion.

### Technical workflow
Use plans, elevations, sections and exploded diagrams. Define foundation, floor, wall, corner, opening, roof, stairs, trim and structural modules; coordinate grid, wall thickness, pivots and material transitions. For machinery and vehicles identify chassis, panels, hinges, suspension, wheels, controls and functional mechanisms. Model internal components only when visible, simulated, repairable or needed for assembly. Keep moving or replaceable parts independent; merge static assemblies when justified by profiling.

### Verification
Test kit permutations, corners, roof joins, door swing, stair traversal, collision, light leaks, mechanical clearance and material continuity.

## Physics-ready assets and ragdolls

### Terminology
- **Rigid body** — Non-deforming simulated object.
- **Soft body** — Deformable simulated object.
- **Physics Asset** — Unreal asset defining skeletal collision bodies and constraints.
- **Constraint** — Rule limiting relative motion.
- **Joint limit** — Allowed angular or linear movement.
- **Center of mass** — Effective balance point of a body.
- **Inertia tensor** — Resistance to rotational acceleration.
- **Convex hull** — Convex collision approximation.
- **CCD (Continuous Collision Detection)** — Collision method reducing tunneling.
- **Ragdoll** — Articulated rigid-body simulation of a skeleton.
- **Physical animation** — Physics bodies driven toward animation poses.
- **Self-collision** — Collision between parts of the same asset.
- **Geometry Collection** — Unreal asset representing clustered fracture pieces.

### Technical workflow
Define collision and simulation intent during blueprinting. Use simplified collision shapes, sensible mass distribution and local joint axes. In UE5 (Unreal Engine 5), configure Chaos rigid bodies and skeletal Physics Assets; align bodies to bones, set joint limits and collision exclusions, test ragdoll transitions and recovery with Animation and Gameplay. Use cloth or deformable simulation only where justified. For destructible assets author fracture boundaries and intact-to-broken state contracts; use Geometry Collections where appropriate. Keep visual mesh, collision and simulation representation distinct.

### Verification
Test falls, contacts, extreme poses, constraint stability, tunneling, sleeping, collision filtering, recovery, performance and network authority where applicable.

[Modeling reference library](REFERENCES.md)
