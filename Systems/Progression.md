# Progression

## Terminology
XP (Experience Points), level curve, skill tree, perk, prestige, soft cap, mastery.

## Technical architecture and implementation
Store progression rules in data assets; validate prerequisites and award XP through authoritative events; version unlock state.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test thresholds, respec, migration and runaway scaling.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
