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

## Survivor-like run and challenge application

Use independent random streams for enemy schedules, card offers, drops and presentation. A fixed-seed challenge should reproduce all gameplay-relevant outcomes, including offer order. Keep eligibility checks outside weighted selection so invalid cards do not silently distort the advertised odds. Test duplicate offers, empty pools, rerolls and progression-phase transitions.

For daily or ranked runs, publish the character, seed policy, modifiers and score rules. Keep the challenge accessible when an account has not unlocked the featured character, and define offline, clock-change and service-outage behavior in [LiveOps](LiveOps.md).

See [Survivor-like / Horde-survival action roguelite](../Genres/Survivors-like.md).

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
