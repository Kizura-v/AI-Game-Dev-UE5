# World technical handbook

[Category overview](README.md) · [Master terminology](../MASTERLIST.md)

Engine-independent workflows. These are reference procedures, not tested project implementations.



## World Building

### Terminology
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

### Technical how-to
Define scale, traversal and landmarks; greybox routes before detailed art; partition streaming regions; use deterministic procedural placement with authored overrides.

### Verification and failure modes
Test route reachability, streaming boundaries, save identity and landmark readability.

## Water

### Terminology
- **FFT Ocean** — Uses frequency-domain wave synthesis for ocean surfaces.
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

### Technical how-to
Select analytic waves for predictable surfaces or simulation for interaction; separate visual waves from authoritative buoyancy where necessary; blend shoreline foam using depth and flow.

### Verification and failure modes
Test shore transitions, underwater camera, buoyancy and reflection artifacts.

## Foliage & Nature

### Terminology
- **Foliage Wind Animation** — Moves plants in response to wind.
- **Vertex Wind** — Displaces plant vertices in shaders.
- **Pivot Painter** — Encodes hierarchical pivots for shader animation.
- **Grass Instancing** — Efficiently renders repeated grass meshes.
- **Grass Interaction** — Bends vegetation around moving objects.
- **Tree Impostors** — Image-based distant tree representations.
- **Foliage Translucency** — Approximates light passing through vegetation.
- **Leaf Backlighting** — Brightens leaves illuminated from behind.
- **Alpha-to-Coverage** — Converts opacity into multisample coverage.
- **Dithered LOD (Level of Detail) Transition** — Gradually swaps detail levels using pixel patterns.
- **Procedural Scattering** — Places assets algorithmically.
- **Biome Rules** — Determines ecology based on environmental conditions.
- **Ground Cover** — Low vegetation and debris covering soil.
- **Rocks & Debris Scattering** — Distributes natural surface objects.
- **Terrain Blending** — Conceals transitions between terrain and assets.
- **Landscape Layers** — Separate terrain material or editing layers.
- **Poisson Disk Sampling** — Distributes points with minimum separation.
- **Succession** — Models ecological change over time.

### Technical how-to
Define biome masks using elevation, moisture and slope; scatter with deterministic seeds and exclusion volumes; instance repeated assets and tune wind and distant representations.

### Verification and failure modes
Check roads remain clear, regeneration is reproducible and alpha overdraw stays within budget.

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


## Scalability and capacity
See [WorldStreaming](../Technical/WorldStreaming.md) and [performance budgets](../Technical/Performance.md). Define design variables and measured workload limits before production.
