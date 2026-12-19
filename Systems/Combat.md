# Combat

## Terminology
Hitbox, hurtbox, wind-up, active frames, recovery, poise, stagger, i-frames, parry, lock-on.

## Technical architecture and implementation
Represent attacks as data with phases, costs and effects; resolve hits once per attack instance; separate animation from authoritative damage. Use Gameplay Ability System (GAS) where complexity warrants it.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test interruption, duplicate hits, latency, stamina and invulnerability boundaries.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
