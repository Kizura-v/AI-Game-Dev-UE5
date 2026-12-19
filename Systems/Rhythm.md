# Rhythm

## Terminology
Beat grid, BPM, latency calibration, timing window, chart, combo.

## Technical architecture and implementation
Use audio-clock-based timing and calibrated input offsets; separate scoring from frame updates.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test drift, device latency, pause and tempo changes.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
