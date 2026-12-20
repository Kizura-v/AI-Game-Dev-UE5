# Progression

## Core mechanic
Change capabilities and access over time.

## Design variables
| Variable | Alternatives |
|---|---|
| Source | experience, usage, quest, research, equipment |
| Levels | character, skill, class, none |
| Allocation | automatic, manual, gear-driven |
| Skills | tree, trainer, book, usage |
| Scaling | linear, exponential, diminishing, bounded |
| Specialization | class, subclass, classless, hybrid |
| Respec | free, paid, limited, irreversible |
| Scope | character, account, faction, settlement |
| Reset | permanent, seasonal, prestige, run |
| Enemies | fixed, level matched, regional, dynamic |
| Stats | base, derived, additive, multiplicative, capped |

## Reference examples
Souls-like attribute allocation, usage-based skills and roguelite meta-progression illustrate different combinations, not mandatory genre rules.

## Architecture implications and trade-offs
Separate base attributes, modifiers, derived values and unlock state; define modifier order, rounding, caps and migration. Test threshold crossings, respec, stacking, reset and reward duplication.

## Terminology
XP (Experience Points), level curve, skill tree, perk, prestige, soft cap, mastery.

## Technical architecture and implementation
Store progression rules in data assets; validate prerequisites and award XP through authoritative events; version unlock state.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test thresholds, respec, migration and runaway scaling.

## Survivor-like run progression application

Separate persistent unlocks from the current run build. A pre-run loadout can narrow the eligible pool, while the run draft decides which synergies develop. Define card eligibility for every build phase and remove completed, incompatible or dead-end offers. Give upgrades visible effects across damage, space control, defense, movement, resource use and interactions; do not make permanent stat grind the only route to viability.

See [Survivor-like / Horde-survival action roguelite](../Genres/Survivors-like.md) for run-build and mode patterns.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
