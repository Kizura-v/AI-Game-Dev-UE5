# Simulation virtualization and level of detail

## Core mechanic
Allocate computation according to gameplay relevance while preserving required outcomes. Simulation LOD (Level of Detail) reduces the complexity or frequency of distant or inactive systems. Virtualization represents entities as lightweight data rather than full actors. Culling skips work; sleeping pauses inactive physics; pooling reuses objects; aggregation combines equivalent state; analytical catch-up computes elapsed progress without replaying every tick.

| Tier | Example representation |
|---|---|
| Full | Nearby interactive actors, collision, animation and decision-making |
| Reduced | Lower-frequency decisions, simplified movement and physics |
| Abstract | Records, quantities, scheduled events or aggregate flows |
| Dormant | Persistent state with no active updates until relevant |

Choose tiers by gameplay importance, distance to all relevant players, visibility, ownership and pending events. Use hysteresis and bounded transition work. Maintain stable identifiers, authoritative state, timestamps and deterministic rules where needed. Promote abstract records to actors without duplicating items; demote only after committing state. A factory may calculate completed batches from elapsed time, but must respect input availability, output capacity, power interruptions and competing consumers. An offscreen NPC (Non-Player Character) may use a schedule rather than full pathfinding, but must not teleport through a player-observed encounter.

UE5 (Unreal Engine 5) candidates include Mass Entity for data-oriented populations, instanced meshes, animation budget allocation, significance management, tick intervals and Chaos sleeping. Select based on measured workload and installed version.

## Mass Entity and MassBattle references

For large populations in Unreal Engine, start with Epic's version-matched [MassEntity overview](https://dev.epicgames.com/documentation/unreal-engine/overview-of-mass-entity-in-unreal-engine?lang=en-US). It explains the data-oriented model: entities composed from fragments, archetypes and chunks, with stateless processors operating on queried batches. Epic's [MassGameplay overview](https://dev.epicgames.com/documentation/unreal-engine/overview-of-mass-gameplay-in-unreal-engine) covers related spawning, representation, simulation Level of Detail (LOD), replication and StateTree systems.

[MassBattle Docs](https://massbattle-doc.netlify.app/) are a useful third-party implementation study built on the Mass Entity framework. The site identifies itself as a UE5.6 plugin reference and documents a data-driven entity configuration, processor pipeline, Mass APIs, flow-field pathfinding and deterministic lockstep networking. Useful starting pages:

- [MassBattle architecture diagrams](https://massbattle-doc.netlify.app/architecture) — processor, rendering, network and module boundaries.
- [MassBattle network sync guide](https://massbattle-doc.netlify.app/networksync) — command-driven deterministic simulation and recovery design.
- [MassBattle feature/API index](https://massbattle-doc.netlify.app/features) — map of the plugin's feature groups and API documentation.

High-value topics to compare with native Mass Entity include data-driven entity configuration and processor batches; flow fields for crowd movement versus A* for individual paths; separating simulation state from rendering; and the costs of deterministic lockstep and resynchronization.

The feature index maps the Fab listing claim of 100,000+ crowd units at 60 FPS to plugin source, while the network guide separately describes a demo running up to 10,000 agents at a 30 Hz fixed step. These refer to different advertised/demo contexts; neither is independently measured here or a universal engine capacity guarantee.

Use MassBattle to study one concrete approach to processing and representing large populations. Do not treat it as a universal Mass Entity recipe: it is a third-party plugin with its own APIs and networking model. Its stated 10,000-agent demo cap and fixed-step/network figures are claims about that plugin's demo, not general Unreal limits or measured capacity for another project. Confirm the plugin's current engine compatibility and installed source before relying on an API. Adopt deterministic lockstep only when the game's networking requirements justify its determinism and resynchronization costs.

For a hybrid action game, Mass Entity may suit large groups of simple, mostly interchangeable units; nearby high-interaction enemies, elites, bosses and the player may need richer Actor-based or hybrid representation. Profile representative workloads before choosing the split.

## Worked examples

[Simulation, queries & scheduling](Optimization/Simulation.md) compares two ways of advancing a perishable load, tests the exact time of failure & explains when a shortcut changes another system’s result.

## Verification
Compare full and abstract simulation outcomes under equivalent inputs; test promotion/demotion, multiple observers, time jumps, save/load, resource conservation, pending interactions and network authority. Avoid approximations that alter competitive outcomes or create exploitable resources. Document acceptable approximation error.

## References
[Unreal Engine documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) — consult installed-version documentation for named tools. See the Mass Entity references above for UE Mass-specific entry points. Guidance and illustrative calculations are not runtime benchmarks.
