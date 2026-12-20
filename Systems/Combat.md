# Combat

## Terminology
- Hitbox (area that can deal a hit)
- Hurtbox (area that can receive a hit)
- Wind-up (pre-attack preparation)
- Active frames (time during which an attack can hit)
- Recovery (post-attack delay)
- Poise (resistance to staggering)
- Stagger (temporary interruption)
- I-frames (invincibility frames)
- Parry (timed defensive deflection)
- Lock-on (automatic target tracking)

## Technical architecture and implementation
Represent attacks as data with phases, costs and effects; resolve hits once per attack instance; separate animation from authoritative damage. Use Gameplay Ability System (GAS) where complexity warrants it.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test interruption, duplicate hits, latency, stamina and invulnerability boundaries.

## Survivor-like and horde combat application

Build pressure through distinct enemy roles and encounter composition, not only increasing enemy health. Each role needs a readable cue, a primary threat and a fair counter. Introduce roles separately before mixing them; limit overlapping high-damage telegraphs so the player can still identify a safe response. Keep boss tells legible with crowd effects present.

For a third-person roster with melee-only builds, all airborne enemies must close into melee reach to attack; do not combine ranged fire with sustained unreachable flight. Ranged boss attacks should use grounded or otherwise melee-reachable phases. Check bosses and encounter mixes against the most reach-limited melee kit.

For a reusable role and encounter pattern, see [Survivor-like / Horde-survival action roguelite](../Genres/Survivors-like.md).

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.


## Core mechanic and design variation
Resolve hostile interactions.

| Variable | Alternatives |
|---|---|
| Timing | real-time, turn-based, simultaneous, pause-and-plan |
| Targeting | manual, lock-on, tab, area |
| Resolution | hitscan, projectile, overlap, statistical |
| Defense | block, dodge, parry, armor |
| Damage | health, limbs, shields, stagger |
| Friendly fire | none, partial, full |
| Resources | stamina, ammo, cooldown, action points |

## Implementation implications and verification
Separate attack intent, hit resolution and presentation; test latency, simultaneous hits and interruption.
