# Game Art — foundation and technical guide

## Why game art exists
Priority order: **clarity → mood → performance**. Show what is interactive, dangerous and relevant before decorating; maintain atmosphere and meet target frame-time budget.

## Roles
Concept and visual development establish direction; environment/prop/character/model artists author objects; texture/material artists describe surfaces; rigging/animation add movement; technical artists own import, rendering, optimization and pipeline constraints. Art direction reconciles all roles.

## Learning to see
- Shape language: recognizable large/medium/small masses, silhouette and functional cues.
- Value and contrast: grayscale hierarchy and focus; avoid foreground/background competition.
- Colour: functional palette, harmony, rarity, safety and accessible distinguishability.
- Lighting: value grouping, time/weather variation and legible interiors.
- Composition and camera: focal points, occlusion, negative space and actual player view.
- Perspective and proportions: use orthographic plans, scale anchors and matched camera comparisons.

## Six questions when reading a screenshot
What do you notice first? What is interactive? What mass/shape hierarchy makes it readable? Which values/colours guide attention? What lighting/material cues convey function and mood? Does it survive the true game camera and runtime conditions?

## Sixteen style families (candidate examples, not completed studies)
| Style | Visual traits | Example games |
|---|---|---|
| Pixel | Deliberate pixel clusters/grids | Celeste, Stardew Valley |
| Voxel | Cubic volume elements | Minecraft, Teardown |
| Low-poly flat | Geometric silhouettes, simple materials | Totally Accurate Battle Simulator, A Short Hike |
| Hand-painted stylized | Painted colour/material form | World of Warcraft, Torchlight II |
| Stylized PBR (Physically Based Rendering) | Exaggerated shape, plausible shading | Fortnite, Overwatch 2 |
| Toon/cel | Shadow bands/contour ink | Hi-Fi Rush, Guilty Gear -Strive- |
| Anime 3D | Graphic faces and controlled highlights | Genshin Impact, Tales of Arise |
| Comic-book | Ink/halftone graphic response | Borderlands 3, XIII |
| PS1 retro | Low geometry, intentionally coarse textures | Signalis, Crow Country |
| PS2 retro | Era-style fog/textures/material limits | Dread Delusion, early Silent Hill |
| Isometric diorama | Controlled camera/composed scene | Hades, Tunic |
| Painterly 3D | Brush and colour-driven materials | Breath of the Wild, Sea of Thieves |
| Photoreal | Physically measured scale/materials/lighting | The Last of Us Part II, Flight Simulator |
| Industrial hard-surface | Machined edges, functional mechanical seams | Armored Core VI, Hardspace: Shipbreaker |
| Minimalist | Few shapes/colours and strong contrast | SUPERHOT, Manifold Garden |
| Mixed media | Deliberately combined visual languages | Cuphead, Pentiment |

## Textures, PBR and patterns
PBR maps: base colour (pigment), normal (micro-surface direction), roughness (reflection spread), metallic (metal/dielectric), AO (contact occlusion), height/displacement (surface relief), emission (self-lit), opacity (coverage). Base colour generally sRGB; numeric/normal maps generally linear. Methods: hand paint, photoscan, procedural, tiling, trim sheets, atlas, decal, vertex paint. For seamless patterns define repeat cell, align edges, offset-test and check obvious visual repetition. Avoid stretched UVs, wrong normals, inconsistent texel density, excess micro-detail and unique texture waste.

## Production pipeline
References/rights → visual goals → orthographic dimensions/component manifest → silhouette → assembly/interfaces → mesh → UV (Texture Coordinates (U and V axes))/texture/material → rig/sockets/collision/LODs (Levels of Detail) → export/import → comparison at gameplay camera → profiling/QA (Quality Assurance). Retain editable sources and provenance.

## Readability and technical constraints
Check silhouettes in grayscale, interaction hierarchy, distinguishable categories, distance and low-light views. No universal polygon budget: profile real CPU (Central Processing Unit)/GPU (Graphics Processing Unit) frame time, draw calls, triangles, Nanite suitability, LOD (Level of Detail)/HLOD (Hierarchical Level of Detail), shader complexity, transparent overdraw, texture streaming and memory. 60 fps ≈ 16.7ms/frame; 30 fps ≈ 33.3ms/frame.

## Reference organization
Use Art/Style, Models/Architecture, Models/Mechanical and Pictures/References with exact pages/clip references. Link copyrighted images unless permissions allow storage.

## Glossary
Silhouette: outer shape. PBR: physically based rendering. UV: 3D-to-texture coordinates. LOD: level of detail. Pivot: transform center. Socket: named attachment. Texel density: texture resolution per world unit. Overdraw: shading a pixel repeatedly. Trim sheet: shared strips of reusable texture.

## Sources to study
[Blender Manual](https://docs.blender.org/manual/en/latest/) · [Epic docs](https://dev.epicgames.com/documentation/en-us/unreal-engine) · [Polycount Wiki](http://wiki.polycount.com/wiki/Polycount) · [Unreal Insights](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-insights-in-unreal-engine).

## Technical handbook
[Terminology, implementation workflows, failure modes and documentation](TECHNICAL.md).
