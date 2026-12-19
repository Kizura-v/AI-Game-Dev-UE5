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
