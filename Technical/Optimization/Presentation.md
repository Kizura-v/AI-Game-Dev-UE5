# What did we pay to put that on screen?

[Optimization](README.md) · [Capture procedure](Profiling.md) · [Epic references](References.md#presentation) · [Art](../../Art/TECHNICAL.md)

One section of a wooden palisade fills half the screen at ground level. Hundreds of sections fit in the view from a hill. A close-up can expose expensive materials. A wide view can expose the cost of preparing hundreds of objects. Keep both camera positions in the test.

Separate the central processing unit (CPU) work of preparing the scene from the graphics processing unit (GPU) work of drawing it. Keep an unchanged image, timing trace & gameplay test for each camera. Record the engine version, renderer, quality settings, output resolution & actual internal render resolution.

## Repeating a modular wall

**Symptom.** The Draw thread grows with every row, even when the rows cover very few pixels. Inspect busy submission work, visible components, material sections & draw calls, the commands that ask the GPU to draw things. Rule out waits first.

**Build the comparison.** Take one representative row with the actual materials, shadows, collision & lighting. Duplicate it to the planned density. Make a second version using an Instanced Static Mesh (ISM) component for compatible wall sections. Each copy gets its own transform. Where compatible, use per-instance data for paint variation. Keep gameplay identity in the construction system. An instance index can change when the collection is edited.

Compare identical views, then remove a wall section, move a tower & cross a streaming boundary. A Hierarchical Instanced Static Mesh (HISM) adds a spatial hierarchy that may help large static groups. Compare the extra maintenance for frequent changes & the chosen rendering path. A single component does not promise one draw across all materials, views, passes & shadows.

**Find the useful group size.** Compare one group per row, per block & per loaded area. Tiny groups can waste submission time. A single merged mesh spanning the whole fort may stay visible when only a corner is in view. Record CPU submission time, GPU time, visible work, memory & the spike when a row changes. Keep the simplest version within budget.

## How far away can I still recognise it?

A level of detail (LOD) is a cheaper representation used when the finer one contributes little to the picture. A hierarchical level of detail (HLOD) can stand in for a group of distant objects. Culling means skipping something the view doesn't need.

For a perspective camera facing a flat object squarely, approximate its height on screen as

`image height in pixels × object height / (2 × forward distance × tan(vertical field of view / 2))`.

At 1080 pixels high, a 60-degree vertical field of view & 100 metres, a two-metre sign spans roughly 19 pixels vertically. A two-centimetre raised rim spans about 0.19 pixels. Try putting the rim in the material or dropping it on the distant version. Keep the warning symbol legible. In an orthographic camera, projected size depends on zoom instead of distance. Measure at the actual zoom limits.

Move through the switch in both directions. Watch the silhouette, reflections, missing lettering, collision, moving shadows & transition flashes. Test scopes, photo mode & alternate cameras if supported. With Nanite, Unreal's virtualized geometry system, remeasure material, instance, shadow & coverage costs. Don't assume changing triangle count fixes a slow pixel shader.

## Rain, glass & the full-screen explosion

Overdraw means shading the same area repeatedly. Four translucent layers each covering half a 1920 × 1080 view describe roughly 4.15 million layer-pixels before other passes. That's an illustration of coverage, not an exact count of shader invocations. The size of the smoke on screen can matter more than how many particles you spawned.

1. Save a view from inside the smoke. Compare GPU pass time with smoke drawing suppressed while keeping the encounter intact. Separately measure the cost of updating the effect.
2. If shading dominates, tighten the particle artwork around the visible smoke, reduce overlapping layers & test a cheaper distant material. Compare the same effect near the lens. A lower particle count with bigger sprites can cost more.
3. If system updates dominate, try combining nearby impacts into fewer simulations in Niagara, the engine's effects system. Check bounds during fast movement. Huge bounds defeat culling. Tiny ones make effects disappear.
4. Assign Niagara Effect Types to apply platform-specific instance limits or emitter reductions. Separate attack warnings from decorative sparks. Test a boss attack in the densest wave on the lowest tier. The safe area & first damage time must still agree with the warning.

## The closed gate that keeps redrawing shadows

Virtual Shadow Maps cache pieces of a shadow. A moving caster or render-state change can invalidate them, forcing work again. Hold the camera & light still. Compare a stationary gate, the same gate with swaying chains & a full opening cycle. Inspect invalidated areas and shadow pass time.

Look for a component setting an unchanged property every frame, oversized bounds, or a material moving vertices in the wind. Separate moving parts from static structure where the saved shadow work outweighs extra components. Try stopping distant decorative movement. Check silhouettes at dusk & during a light change. Forcing an actually moving object to keep an old shadow leaves a visible error.

For indoor scenes, compare the number & overlap of shadow-casting lights. If the time of day never changes, evaluate precomputed lighting where the renderer supports it. Price build time, stored lighting data & moving objects. If changing light is a gameplay cue, keep it in the comparison.

## Costs outside the renderer

| What spikes | Try this first | How it can fail |
| --- | --- | --- |
| Skeletal animation in a crowd | Compare Unreal’s Animation Budget Allocator on eligible meshes. Prioritise close combatants, reduce distant pose work & inspect update rates. | A reduced pose delays a hand socket, hit test or gameplay event. Replay the hit with and without throttling. |
| User interface (UI) while a ledger is open | In Unreal Motion Graphics (UMG), update changed rows from the inventory event. Reuse visible rows for long lists. Cache stable layout & paint work through invalidation. | A recycled row still listens to the previous item. Scroll, sort, remove & reopen. Check focus, values & input latency. |
| Hundreds of similar engine sounds | Use Sound Concurrency groups for background motors. Compare limiting distant loops with one regional ambience. Reserve a separate path for warnings. | Active components can occupy slots even while silent. Test the alarm during saturation & listen for abrupt cutoffs. |
| First appearance of a material | Compare pipeline creation with package load & registration timestamps. Cut unused static feature combinations before mass authoring. | One giant material can move cost into every pixel. Test the actual compiled variants & [first-use capture](Profiling.md#4-separate-first-use-from-repeated-cost). |

## What to hand the artist

Give the artist the camera, supported tier, current pass cost, allowed cost, what must remain readable & two matching captures. “Reduce polygons” leaves them guessing. “The attack warning disappears against the smoke from the far camera. Keep its outline, halve the overlapping smoke layers for one test & repeat the encounter” gives them an experiment.

Keep the original asset until the new version passes the [comparison](Evidence.md). Diagnostic switches are useful for identifying causes. Shipping a missing storm, warning or shadow requires a separate design decision.
