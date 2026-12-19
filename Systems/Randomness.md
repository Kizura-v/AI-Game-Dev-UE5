# Randomness

## Terminology
- PRNG (Pseudo-Random Number Generator)
- Seed (starting value for reproducible randomness)
- Weighted table (outcomes with different selection probabilities)
- Shuffle bag (randomized pool drawn without replacement until refill)
- Entropy (uncertainty or randomness in a source)
- Pity (reward protection after unsuccessful draws)
- Deterministic replay (reproducing outcomes from the same inputs and state)

## Technical architecture and implementation
Use explicit random streams such as FRandomStream for reproducible generation; isolate streams by subsystem; normalize weights and record seeds.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test distributions, zero weights, reproducibility and save restoration.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
