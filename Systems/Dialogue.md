# Dialogue

## Terminology
Dialogue node, choice, condition, localization key, bark, relationship.

## Technical architecture and implementation
Separate text and voice assets from branching conditions; evaluate choices against state and record outcomes.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test missing localization, unavailable choices and save/resume.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
