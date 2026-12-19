# Racing

## Terminology
Checkpoint, lap, racing line, sector, ghost, rubber banding.

## Technical architecture and implementation
Validate ordered checkpoint crossings and lap timing; use vehicle or arcade movement contracts; record ghost samples.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test shortcuts, reverse crossing, resets and timing precision.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
