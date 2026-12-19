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

## Verification
Compare full and abstract simulation outcomes under equivalent inputs; test promotion/demotion, multiple observers, time jumps, save/load, resource conservation, pending interactions and network authority. Avoid approximations that alter competitive outcomes or create exploitable resources. Document acceptable approximation error.

## References
[Unreal Engine documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) — consult installed-version documentation for named tools. Guidance and illustrative calculations are not runtime benchmarks.
