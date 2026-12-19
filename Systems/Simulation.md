# Simulation

## Terminology
Fixed timestep, state update, agent, emergent behavior, time dilation, abstraction.

## Technical architecture and implementation
Define simulation units, update order and conservation rules; decouple visual updates; use spatial partitioning and level-of-detail simulation.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test time scaling, stability, reproducibility and large populations.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.


## Scalability and capacity
See [SimulationScaling](../Technical/SimulationScaling.md) and [performance budgets](../Technical/Performance.md). Define design variables and measured workload limits before production.
