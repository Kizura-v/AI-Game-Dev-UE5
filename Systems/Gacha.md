# Gacha

## Terminology
- Banner (limited or permanent reward pool)
- Rarity (reward tier)
- Pull (one randomized draw)
- Pity (reward protection after unsuccessful draws)
- Guarantee (rule ensuring a specified reward)
- Duplicate conversion (exchange of repeat rewards)
- Rate disclosure (publication of actual draw probabilities)

## Technical architecture and implementation
Use auditable weighted draws and explicit guarantee state; disclose actual probabilities and costs; separate purchases from draw resolution; support spending controls and applicable age/legal safeguards.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test probability math, pity boundaries, refunds and transaction idempotency; avoid manipulative spending design.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
