# Inventory

## Core mechanic
Store, organize, transfer and consume items.

## Design variables
| Variable | Alternatives |
|---|---|
| Capacity | slots, weight, volume, spatial grid, unlimited |
| Representation | stack, unique instance, abstract resource |
| Organization | manual, automatic, filters |
| Equipment | fixed slots, layers, modular |
| Access | local, nearby, base-wide, global |
| Transfer | drag, quick transfer, automatic routing |
| Condition | durability, spoilage, charges, permanent |
| Death | retain, partial loss, corpse, full loss |
| Crafting | personal, connected, reserved |
| Encumbrance | hard cap, speed penalty, stamina penalty, none |

## Reference examples
Diablo-style spatial grids, Minecraft-style stacks and slots, weight-based role-playing inventories are illustrative patterns; exact rules vary by title and version.

## Architecture implications and trade-offs
Separate item identity, ownership, container capacity and presentation. Define stack equivalence, reservation and atomic transfer across containers. Test simultaneous crafting, full destinations, split/merge, nested storage and rollback.

## Terminology
Stack, slot, weight, equipment, affix, durability, item instance, loot table.

## Technical architecture and implementation
Separate item definitions from unique instances; use atomic transfers, stable IDs (Identifiers) and explicit capacity rules.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test duplication, full inventory, equip conflicts and save/load.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
