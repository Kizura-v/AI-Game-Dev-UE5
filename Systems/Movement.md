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


## Core mechanic and design variation
Move entities through the world.

| Variable | Alternatives |
|---|---|
| Control | direct, click-to-move, grid, waypoint |
| Dynamics | kinematic, physics, hybrid |
| Speed | fixed, acceleration, momentum |
| Traversal | jump, climb, swim, fly, grapple |
| Constraints | stamina, terrain, encumbrance |
| Orientation | camera, movement, aim, independent |

## Implementation implications and verification
Define collision, input mapping, movement authority and prediction; test slopes, steps and transitions.
