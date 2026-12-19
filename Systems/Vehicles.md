# Vehicles

## Terminology
- Torque curve (rotational force versus engine speed)
- Gearing (ratios transferring rotation and torque)
- Slip ratio (difference between wheel and ground speed relative to reference speed)
- Suspension travel (available suspension movement)
- Sprung mass (mass supported by suspension)
- Traction (grip transferring force to ground)
- Differential (mechanism allowing driven wheels different speeds)
- Buoyancy (upward force from displaced fluid)

## Technical architecture and implementation
Define mass, center of gravity, wheel contacts and drivetrain; use Chaos Vehicles for suitable wheeled vehicles; implement aircraft and boats with appropriate force models.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test braking, slopes, collisions, network correction and frame-rate sensitivity.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.


## Core mechanic and design variation
Enable transport or vehicle operation.

| Variable | Alternatives |
|---|---|
| Control | arcade, simulation, hybrid |
| Locomotion | wheels, tracks, legs, flight, water |
| Construction | fixed, modular, procedural |
| Energy | fuel, battery, unlimited |
| Damage | health, components, deformation |
| Crew | single, multi-seat, autonomous |
| Camera | cockpit, chase, orbit |

## Implementation implications and verification
Separate vehicle state, control, physics and visual components; test occupancy and authority.
