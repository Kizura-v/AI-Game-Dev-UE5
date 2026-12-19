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


## Core mechanic and design variation
Exchange narrative information and choices.

| Variable | Alternatives |
|---|---|
| Presentation | text, voiced, cinematic, ambient |
| Structure | linear, branching, hub |
| Conditions | skills, reputation, items, flags |
| Timing | paused, live, timed |
| Choices | explicit, hidden, free text |
| Consequences | local, persistent, delayed |

## Implementation implications and verification
Separate dialogue graph, conditions, effects and localization; validate branches and interruption.
