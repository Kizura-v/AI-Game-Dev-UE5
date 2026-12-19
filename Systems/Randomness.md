# Randomness

## Terminology
PRNG, seed, weighted table, shuffle bag, entropy, pity, deterministic replay.

## Technical architecture and implementation
Use explicit random streams such as FRandomStream for reproducible generation; isolate streams by subsystem; normalize weights and record seeds.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test distributions, zero weights, reproducibility and save restoration.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
