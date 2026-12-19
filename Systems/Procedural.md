# Procedural

## Terminology
PCG, seed, grammar, noise, constraint solver, chunk, room graph.

## Technical architecture and implementation
Generate topology before decoration; use deterministic streams and constraints; validate connectivity; use UE PCG for appropriate spatial generation.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test many seeds, unreachable areas, streaming and generation cost.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
