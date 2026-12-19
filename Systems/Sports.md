# Sports

## Terminology
Possession, foul, scoring, match clock, season, fixture, rating.

## Technical architecture and implementation
Model rules as match state and validated events; separate physical simulation from scoring decisions.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test ties, overtime, boundaries and replay consistency.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
