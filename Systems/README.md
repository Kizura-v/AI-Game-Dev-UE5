# Reusable game systems

Select only systems required by the game design. Genre guides compose these modules; shared rules belong here rather than in duplicated genre documents.

- [Combat](Combat.md)
- [Vehicles](Vehicles.md)
- [Progression](Progression.md)
- [Inventory](Inventory.md)
- [Randomness](Randomness.md)
- [Economy](Economy.md)
- [Gacha](Gacha.md)
- [Quests](Quests.md)
- [Dialogue](Dialogue.md)
- [Movement](Movement.md)
- [Procedural](Procedural.md)
- [Survival](Survival.md)
- [Construction](Construction.md)
- [Strategy](Strategy.md)
- [Sports](Sports.md)
- [Racing](Racing.md)
- [Stealth](Stealth.md)
- [Puzzle](Puzzle.md)
- [Multiplayer](Multiplayer.md)
- [Persistence](Persistence.md)
- [Simulation](Simulation.md)
- [LiveOps](LiveOps.md)
- [Horror](Horror.md)
- [Rhythm](Rhythm.md)
- [CardGames](CardGames.md)
- [Platforming](Platforming.md)
- [Social](Social.md)

## System design standard
Every system must describe its core mechanic, terminology, independent design variables and alternatives, reference examples (with version and evidence status), trade-offs, dependencies, technical architecture, production contract and verification. Do not prescribe a genre's usual implementation as the only option. Select combinations against player goals, accessibility, performance and scope; record selected and rejected alternatives before implementation. Separate authoring, presentation and authoritative runtime rules. Reuse shared inventory, transactions, persistence and input contracts. Existing short system pages are baseline entries awaiting detailed variation analysis.

- [Camera systems](Camera.md)


## Performance-first feasibility gate
Apply [performance feasibility and capacity planning](../Technical/PerformancePlanning.md) before committing to expensive systems, world scale or mass asset production. Define target hardware, workload counts, resource budgets, core versus negotiable features, measured risk spikes and integrated regression gates. Do not treat estimates as measured limits. Escalate budget conflicts requiring major design changes; preserve core mechanics where feasible and reallocate only the constrained resource. Overseer owns acceptance, Technical owns measurement, specialists own their costs.
