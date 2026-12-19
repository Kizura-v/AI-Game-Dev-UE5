# Stealth

## Terminology
Detection meter, line of sight, hearing, suspicion, alert state, cover.

## Technical architecture and implementation
Use perception events and explicit suspicion transitions; distinguish player-visible feedback from NPC (Non-Player Character) knowledge.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test occlusion, sound propagation, alert decay and shared knowledge.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
