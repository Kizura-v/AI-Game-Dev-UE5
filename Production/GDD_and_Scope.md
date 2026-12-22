# GDD and product scope

A Game Design Document (GDD) records the product's intended player experience and the rules that make it work. Treat it as a living, navigable decision set, not a giant prose file that is written once and ignored. Keep each rule testable and link it to the system, content, implementation owner and acceptance evidence that depend on it.

## Start with a product brief

Before detailed design, write a one-page brief with:

- Product pitch, genre, audience, player fantasy and intended platforms.
- Core player loop and what players do repeatedly.
- One or two clear differentiators and why the game deserves its scope.
- What players accomplish, how the action should feel & what they take away after stopping.
- Time to a satisfying stopping point, what carries over, difficulty, progression & any reason to return. Separate the time needed tonight from the commitment across sessions.
- Business model and release model, if known.
- Known constraints: team, time, budget, engine, licensed assets, online services and target hardware.
- Three largest risks and the cheapest experiment that can reduce each risk.

If the audience, platform or core loop is unknown, record it as a decision gate. Do not make detailed production estimates on a hidden assumption.

## Before expanding scope

[Play the core interaction](../Game-Dev-Guide.md#3-play-the-part-youre-counting-on) before committing to a catalogue of content. Record what the player tried, what held their attention & what would change the design. Use the [hardware budget](../Technical/Optimization/README.md#build-a-budget-you-can-revise) and the time it took to finish a second representative encounter to check the proposed scale.

For an optional idea, keep the intended player benefit, a lower-cost alternative & the condition that would justify reopening it. If the appeal depends on a custom system, cooperative play or a specific device, put that dependency in the earliest useful test.

## Living design document structure

Use local pages by system and link them from the GDD index. A useful structure is:

1. **Product and pillars:** target player, intended experience, success measures, exclusions and non-goals.
2. **Core loop and modes:** actions, encounter flow, fail/retry, completion, session boundaries and mode-specific rules.
3. **Controls and feedback:** inputs, camera, movement, accessibility, telegraphs, hit feedback, tutorials and settings.
4. **Progression and economy:** run and persistent progression, reward sources/sinks, unlock rules, randomness, caps and recovery from bad luck.
5. **Content model:** characters, enemies, levels, items, narrative, audiovisual needs, variants and content counts.
6. **UI and information:** screen flow, required information, interaction states and error states.
7. **Technical design links:** authoritative state, save schema, data ownership, networking, performance targets, tools and platform constraints.
8. **Risk and validation:** unknowns, prototypes, playtest questions, acceptance criteria and evidence.
9. **Change log:** decision, date, reason, affected pages and migration/rollback notes.

Do not bury architectural decisions in a character brief or art direction in a code ticket. Link supporting technical, art, audio, narrative and production plans.

## Supporting production documents

A GDD alone cannot ship a game. Keep these related artifacts in the project:

- **Technical design contracts:** API/event ownership, data schemas, authority, save migration, network replication, performance budgets and failure behavior.
- **Content catalogs:** one row per character, ability, enemy, map, item or encounter; track authored, integrated, verified and polished states independently.
- **Production plan:** dependency order, milestones, owners, estimates, external dependencies and risk buffer.
- **QA plan:** test matrix, supported configurations, severity, regression evidence and release-blocker definitions.
- **Platform submissions:** store metadata, builds, age ratings, privacy disclosures, licenses, platform services and approval lead time.
- **Live-product plan:** monitoring, triage, update pipeline, community communication, rollback and future content capacity.

Use stable requirement IDs where useful. A release feature should trace from design intent to implementation and then to a test or review artifact. Link each acceptance gate to evidence such as a packaged build, video, automated result, profiling capture or signed review.

## Scope and change control

For each feature, record:

- What the player can notice, decide, feel or change. Identify the smallest test of that value & a cheaper way to achieve it.
- What the feature costs on the minimum machine and in developer hours. Include custom tools, repeat authoring, integration, testing & maintenance. Name what would get less time if the feature goes ahead.
- Required dependencies and what it may block.
- [Smallest playable test](Playtesting.md), what would change the decision, first complete playable version and final release version.
- Content, animation, UI, audio, accessibility, localization and platform cost.
- Failure modes and how QA can observe them.
- Release tier: launch requirement, post-launch candidate, experiment or rejected idea.

When scope changes, update affected design, production, QA and release documents together. Preserve the previous decision in an archive or change log when it was already used for implementation. Never let a brainstorm silently become a launch promise.

## Milestone gates

| Gate | Evidence required to exit |
|---|---|
| Feasibility | Core loop, target player, platform assumptions and biggest risks are written; high-risk unknowns have experiments. |
| Pre-production | Pillars and scope are stable; technical architecture and pipelines are plausible; vertical-slice acceptance criteria are agreed. |
| Vertical slice | Representative play at target quality, [player observations](Playtesting.md), performance evidence & the cost of making another encounter support the decision to proceed. Record what remains untested across sessions. |
| Production | Content and system pipelines are repeatable; content counts, dependencies and owners are visible. |
| Alpha | All major systems are present and integrated; temporary content may remain; critical system risks are being closed. |
| Content complete | No launch content is missing; remaining work is tuning, bug fixes, performance, accessibility and polish. |
| Release candidate | Packaged build passes platform, regression, save, performance and store readiness gates. |
| Post-launch | Team owns support, monitoring, patch triage and a sustainable future-content pipeline. |

A milestone is complete only when its exit evidence exists. Calendar dates do not make an unfinished gate pass.
