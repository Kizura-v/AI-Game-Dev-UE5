# Persistence

## Terminology
Save slot, schema version, checkpoint, migration, snapshot, rollback.

## Technical architecture and implementation
Persist stable IDs (Identifiers) and versioned data; use atomic writes and migration paths; distinguish durable state from transient actors.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test interrupted writes, old saves, missing content and corruption.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
