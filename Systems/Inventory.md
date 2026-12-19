# Inventory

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
