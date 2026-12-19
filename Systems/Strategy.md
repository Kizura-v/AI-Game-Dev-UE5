# Strategy

## Terminology
Fog of war, command queue, formation, tech tree, influence map, turn order.

## Technical architecture and implementation
Separate commands from simulation; define deterministic turn or tick ordering; use spatial queries and batched AI updates.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test simultaneous commands, visibility, path congestion and large populations.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
