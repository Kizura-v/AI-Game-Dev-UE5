# Movement

## Terminology
Acceleration, friction, coyote time, jump buffer, mantle, root motion, traversal.

## Technical architecture and implementation
Use Character Movement or an appropriate movement component; define movement states and collision queries; reconcile animation and gameplay motion.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test slopes, ledges, transitions, input latency and network prediction.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
