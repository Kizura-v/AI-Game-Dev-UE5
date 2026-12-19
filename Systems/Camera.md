# Camera systems

See [cinematography](../Video/Camera.md) for authored shot design and [performance](../Technical/Performance.md) for budgets.


## Core mechanic and design variation
Present the world and map player intent to gameplay without compromising authority.

| Variable | Alternatives |
|---|---|
| Perspective | first-person, third-person, shoulder, overhead, isometric, side-on, cockpit, chase, fixed, rail, orbit, spectator, photo, hybrid |
| Projection | perspective, orthographic |
| Anchor | eyes, head, body, vehicle, target, world, group centroid |
| Control | direct, follow, free, edge scroll, drag pan, scripted |
| Rotation | yaw/pitch free, fixed, stepped, automatic |
| Zoom | focal length, dolly distance, orthographic width |
| Movement mapping | camera-relative, world-relative, character-relative, cursor-directed |
| Aim | center reticle, cursor ray, lock-on, independent turret |
| Obstruction | spring arm, sweep, fade, cutaway, roof hiding |
| Framing | dead zone, look-ahead, shoulder swap, multi-target |
| Transitions | cut, blend, contextual, user toggle |
| Visibility | fog of war, line of sight, spectator restrictions |
| Comfort | shake, head bob, recoil, horizon stabilization, sensitivity, FOV (Field of View) |
| Display | split screen, ultrawide, VR (Virtual Reality), picture-in-picture |

## Implementation implications and verification
First-person: separate viewmodel and world model where needed; validate muzzle obstruction independently of camera ray. Third-person: sweep camera boom, resolve shoulder occlusion and camera-to-muzzle parallax. RTS (Real-Time Strategy): pan, edge scroll, terrain height, map bounds, cursor-centered zoom, drag selection, minimap jump and fog-of-war. Top-down action: follow target, cursor aiming and roof fading. Isometric is a viewing orientation, not necessarily orthographic. Side-scrolling: dead zones, look-ahead, axis constraints. Cockpit/chase: vehicle-relative anchor, horizon and vibration controls. Hybrid: explicit mode transitions and input ownership. Use local camera state, authoritative interaction validation and bounded streaming sources; do not reveal hidden enemy state to free cameras. Test clipping, aim alignment, transitions, high-speed movement, zoom extremes, accessibility and split-screen cost.

## UE5 (Unreal Engine 5) references
- [Player-controlled cameras](https://dev.epicgames.com/documentation/unreal-engine/quick-start-guide-to-playercontrolled-cameras-in-unreal-engine-cpp)
- [Orthographic camera](https://dev.epicgames.com/documentation/en-us/unreal-engine/orthographic-camera-in-unreal-engine) — use standard Camera Component; Cine Camera does not support orthographic projection in documented 5.9 version.
- [Gameplay Camera System](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-camera-system-quick-start) — experimental in 5.9; evaluate shipping risk before adoption.
Use Camera Component, Spring Arm and Player Camera Manager as appropriate. Camera mode data defines parameters; a single director resolves priority and transitions. No runtime tests performed.
