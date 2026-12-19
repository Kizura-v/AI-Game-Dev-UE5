# Survival

## Terminology
Hunger, thirst, exposure, shelter, decay, gathering, crafting.

## Technical architecture and implementation
Use bounded resource rates and environmental modifiers; separate simulation time from presentation; define offline progression explicitly.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test starvation boundaries, pause, time skips and save/load.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
