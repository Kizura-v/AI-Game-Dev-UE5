# Procedural

## Terminology
- PCG (Procedural Content Generation)
- Seed (starting value for reproducibility)
- Grammar (rules for generating structures)
- Noise (structured variation function)
- Constraint solver (algorithm finding valid arrangements)
- Chunk (bounded region of generated content)
- Room graph (rooms and their connections)

## Technical architecture and implementation
Generate topology before decoration; use deterministic streams and constraints; validate connectivity; use UE PCG for appropriate spatial generation.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test many seeds, unreachable areas, streaming and generation cost.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.


## Scalability and capacity
See [WorldStreaming](../Technical/WorldStreaming.md) and [performance budgets](../Technical/Performance.md). Define design variables and measured workload limits before production.


## Core mechanic and design variation
Generate content from rules.

| Variable | Alternatives |
|---|---|
| Timing | offline, startup, streaming |
| Seed | fixed, random, shared |
| Method | noise, grammar, constraints, simulation |
| Scope | terrain, quests, loot, layouts |
| Authorship | pure procedural, hybrid |
| Persistence | seed, delta, snapshot |

## Implementation implications and verification
Version generators and stable IDs; validate connectivity, reproducibility and bounded work.
