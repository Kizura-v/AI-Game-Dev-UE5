# Construction

## Core mechanic
Create, modify, repair and dismantle world structures.

## Design variables
| Variable | Alternatives |
|---|---|
| Placement | free, grid, socket, hybrid |
| Granularity | voxels, blocks, panels, complete structures |
| Scaling | fixed, scalable, variable length |
| Rotation | incremental, continuous, surface aligned |
| Material sourcing | personal, nearby containers, base network |
| Execution | instant, hold-to-build, staged, worker |
| Planning | transient preview, persistent blueprint, whole structure plan |
| Blueprint collision | none, walkable, scaffolding |
| Support | none, support chains, load simulation |
| Demolition | block, module, assembly |
| Refund | full, partial, none |
| Terrain | deform, foundation, conform |
| Permissions | personal, faction, territory |

## Reference examples
Enshrouded: block-scale editing and larger shapes; Valheim: modular snapping, support and personal inventory sourcing; Dune: Awakening: hold-to-build progress and construction interface; Windrose: persistent walkable previews enabling planning and top-down assembly. These are contributor observations, not independently verified; confirm game version, settings and exceptions before citing as fact.

## Architecture implications and trade-offs
Separate planned and completed entities; define preview collision independently from structural support, navigation and resource cost. Reserve resources atomically at the chosen construction stage; cancel and refund according to policy. Test top-down assembly, inaccessible roofs, preview abuse, competing builders and save/load.

## Terminology
Snap grid, socket, footprint, occupancy, structural support, placement preview.

## Technical architecture and implementation
Validate placement against authoritative occupancy and support rules; use modular transforms and atomic resource transactions.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test overlap, demolition, refunds, multiplayer races and persistence.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
