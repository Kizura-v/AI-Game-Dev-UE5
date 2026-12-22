# Reading the evidence

[Game-Dev Guide](../../Game-Dev-Guide.md) · [Optimization handbook](README.md) · [Reference card convention](../../Management/reference-cards.md)

**Review date** 2026-12-22 · **Owners** Design for the history notes, Technical for the engineering notes. The section names and linked titles identify each reference.

**Status & rights.** Inspected the relevant public text, source excerpts or slides for the points below. Each entry identifies what the source supports. Applications to the fictional harbour are original suggestions. No engine comparison, adoption of third-party code or asset clearance is implied. Links are for reading. No permission to redistribute material or use it for model training is assumed. Check the rights holder’s terms separately before reusing code, art, recordings or data.

## History and design

| Source & locator | What to look at | Question to take back to your game |
| --- | --- | --- |
| Computer History Museum, [Spacewar!](https://www.computerhistory.org/pdp-1/spacewar/), development & controls | Early contributors, two players, computation of motion & gravity | How many decisions can two people get from one shared rule? |
| Nintendo, [Iwata Asks, Original Super Mario Developers, part 3](https://iwataasks.nintendo.com/interviews/wii/mario25th/4/2/), discussion of cartridge space | Nakago's recollection of bytes available for additional blocks | What could the player do with the resources you recover? |
| id Software, [Doom, linuxdoom-1.10 renderer](https://github.com/id-Software/DOOM/blob/master/linuxdoom-1.10/r_bsp.c), `R_RenderBSPNode` & `R_CheckBBox` | Traversal order & bounding-box rejection in this released source version | What group of work can you safely rule out with one test? |
| Andy Gavin, [Making Crash Bandicoot, part 3](https://all-things-andy-gavin.com/2011/02/04/making-crash-bandicoot-part-3/), camera & visibility experiments | Branching camera tracks, precomputation, tools & memory | Which assumptions about the camera have become production commitments? |
| Michael Booth, Valve, [The AI (Artificial Intelligence) Systems of Left 4 Dead](https://cdn.fastly.steamstatic.com/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf), 2009, slides on adaptive dramatic pacing near the end | Team intensity influences population timing | How much breathing room does the player need to make a plan? |
| ConcernedApe, [Stardew Valley, Who made it?](https://www.stardewvalley.net/faq/) | Solo work on version 1.0, development duration & later contributors | How much time will integration & maintenance take after content exists? |
| Harkonnen, Wube Software, [Friday Facts 176](https://www.factorio.com/blog/post/fff-176), 2017, transport lines & blocked belts | Gaps, compression, transfers & the trade-off in position lookup | Which queries get more expensive when movement gets cheaper? |
| Glenn Fiedler, [Fix Your Timestep!](https://gafferongames.com/post/fix_your_timestep/), semi-fixed steps & accumulator | Catch-up steps can create more work than the simulation can retire | What happens when one missed deadline causes the next one? |

## Capture tools

Epic Games documentation for Unreal Engine 5. The inspected results included 5.8 for the Insights channel reference and 5.9 for the tool guides. The documentation selector can change. Match the installed release, build configuration, platform & graphics backend before relying on a command.

- [Stat Commands](https://dev.epicgames.com/documentation/unreal-engine/stat-commands-in-unreal-engine?lang=en-US) covers the Unit readout. Use it to choose a timeline investigation.
- [Unreal Insights Reference](https://dev.epicgames.com/documentation/unreal-engine/unreal-insights-reference-in-unreal-engine-5?lang=en-US) lists trace channels, dependencies & file output. [Trace Quick Start](https://dev.epicgames.com/documentation/unreal-engine/trace-quick-start-guide-in-unreal-engine?lang=en-US) covers bookmarks. [Console Commands Reference](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-console-commands-reference) documents trace status & stopping.
- [Timing Insights](https://dev.epicgames.com/documentation/unreal-engine/timing-insights-in-unreal-engine) explains the Frames, Timers, Callers & Callees views. [Developer Guide to Tracing](https://dev.epicgames.com/documentation/unreal-engine/developer-guide-to-tracing-in-unreal-engine?lang=en-US) describes adding named timing scopes.
- [Memory Insights](https://dev.epicgames.com/documentation/unreal-engine/memory-insights-in-unreal-engine?lang=en-US) describes tracing from process startup, packaged Development mode & asset metadata.
- [Pipeline State Object (PSO) Precaching](https://dev.epicgames.com/documentation/unreal-engine/pso-precaching-for-unreal-engine) covers validation, tracking levels & diagnostic statistics. Correlate events with the actual stall.

## Presentation

- [Instanced Static Mesh Component](https://dev.epicgames.com/documentation/unreal-engine/instanced-static-mesh-component-in-unreal-engine) discusses hierarchical & non-hierarchical instances and level of detail. Measure both steady views & edits.
- [Virtual Shadow Maps](https://dev.epicgames.com/documentation/unreal-engine/virtual-shadow-maps-in-unreal-engine?application_version=5.9), caching section, explains invalidation by changing geometry or render state.
- [Scalability and Best Practices for Niagara](https://dev.epicgames.com/documentation/unreal-engine/scalability-and-best-practices-for-niagara?lang=en-US) describes Effect Types and reducing system instances, emitters or particles.
- [Animation Budget Allocator](https://dev.epicgames.com/documentation/en-us/unreal-engine/animation-budget-allocator-in-unreal-engine) describes prioritising skeletal meshes within a processing budget.
- [Unreal Motion Graphics optimization guidelines](https://dev.epicgames.com/documentation/unreal-engine/optimization-guidelines-for-umg-in-unreal-engine) discusses invalidation, painting & event-driven updates.
- [Sound Concurrency Reference Guide](https://dev.epicgames.com/documentation/unreal-engine/sound-concurrency-reference-guide) explains Max Count, active components & resolution rules.

## Loading & multiplayer

- [World Partition](https://dev.epicgames.com/documentation/unreal-engine/world-partition-in-unreal-engine), streaming sources, covers loading a teleport destination before moving the player. Check gameplay readiness independently.
- [Texture Streaming Metrics](https://dev.epicgames.com/documentation/unreal-engine/texture-streaming-metrics-in-unreal-engine?lang=en-US) defines the memory pool and mip counters used by `stat streaming`.
- [Networking Insights](https://dev.epicgames.com/documentation/unreal-engine/networking-insights-in-unreal-engine?lang=en-US) documents recording verbosity, connections, packets & event sizes.
- [Actor Network Dormancy](https://dev.epicgames.com/documentation/unreal-engine/actor-network-dormancy-in-unreal-engine?lang=en-US) describes waking or flushing the owner before changes to replicated state.

Treat each source as evidence for its particular mechanism. All sample timings, counts, quality targets, harbour rules & test thresholds in this handbook are examples. A project's own target-device captures decide whether a technique helps.
