# Gacha

## Terminology
Banner, rarity, pull, pity, guarantee, duplicate conversion, rate disclosure.

## Technical architecture and implementation
Use auditable weighted draws and explicit guarantee state; disclose actual probabilities and costs; separate purchases from draw resolution; support spending controls and applicable age/legal safeguards.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test probability math, pity boundaries, refunds and transaction idempotency; avoid manipulative spending design.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
