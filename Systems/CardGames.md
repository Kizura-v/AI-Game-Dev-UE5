# CardGames

## Terminology
Deck, hand, draw, discard, mulligan, stack, trigger, priority.

## Technical architecture and implementation
Use explicit zone transitions and ordered effect resolution; separate hidden information and authoritative rules.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test simultaneous triggers, empty decks, invalid actions and replay.

## References
[UE5 (Unreal Engine 5) documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
