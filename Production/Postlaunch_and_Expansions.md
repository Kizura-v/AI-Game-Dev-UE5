# Post-launch and expansions

Plan support before release. A shipped product needs a maintained build pipeline, a person responsible for incoming reports, a safe update path and capacity for urgent fixes. Content cadence is valuable only when it does not displace stability work.

## Patch classes

| Class | Typical content | Release approach |
|---|---|---|
| Hotfix | Crash, save loss, security issue, severe progression blocker | Smallest safe change; accelerate review without skipping regression or monitoring |
| Maintenance patch | Compatibility, performance, smaller bugs and usability | Batch related fixes; publish concise notes and verify supported configurations |
| Content update | New playable content, enemies, modes or systems | Complete content, tuning, save compatibility, release notes and regression |
| Expansion/DLC | Large new feature or content package, possibly paid | Separate value, scope, pricing, platform entitlements, compatibility and support decision |

## Patch pipeline

1. Collect reports from crash systems, support, player feedback, platform reviews and opt-in telemetry.
2. Triage severity, affected builds, reproduction rate, affected population and workarounds.
3. Reproduce on a pinned packaged build; create a minimal fix and regression coverage.
4. Test on private distribution branches/tracks and the minimum supported configuration.
5. Check save migration, online protocol compatibility, entitlements, download size and store metadata.
6. Release gradually where supported; monitor crash, performance, save and support signals.
7. Halt, roll back or hotfix if agreed thresholds are crossed; communicate resolution.
8. Record root cause, prevent recurrence and update the release checklist or production guide when systemic.

Keep the previous known-good build and release artifacts. Version save data explicitly, migrate forward safely, and test interrupted updates. For online games, roll client and server changes in a compatible order. Store platforms have different rollback controls, so rehearse the real path before launch.

## Sustainable content cadence

Choose cadence from measured production throughput, QA capacity, support load and cost, not marketing optimism. Separate the content pipeline into design, prototype, production, integration, balance, QA, release-ready and announced states.

For recurring content such as playable characters:

- Finish and verify more than the next item before announcing a fixed schedule.
- Keep a release-ready reserve plus work already moving through production.
- Do not let the reserve hide unfinished features included in the launch promise.
- Announce a character/date only when scope, integration and packaged-build checks are stable.
- Pair new content with bug fixes, tuning and clear patch notes when possible.
- If the reserve shrinks or quality slips, tell players early and adjust cadence.

A good update makes the game healthier or gives players a worthwhile new reason to return. Repeated cosmetic posts without meaningful game value can weaken trust. Avoid promising years of exact dates before the team has proven throughput.

## Expansion planning

Treat expansions as products with their own brief, audience value, dependency map, budget, QA and platform requirements. Decide whether an update is free, paid, an optional DLC entitlement or a sequel-scale feature. Check whether splitting content affects matchmaking, save files, player population, cross-play, pricing, refunds, store ratings or existing owners.

Plan for:

- New-player onboarding when returning players already know the systems.
- Content combinations with every existing character, enemy, mode and map.
- Save and network compatibility across owners and non-owners.
- Localization, accessibility, store assets, review and certification.
- Additional moderation, server, support and analytics costs.
- A rollback or disable path for a faulty update.

Maintain a ranked backlog of player problems and expansion candidates. Re-evaluate it after each update using evidence, while keeping product pillars and shipped promises stable.

## Community communication

Publish specific patch notes: what changed, important fixes, known issues and any action players need to take. Separate confirmed work from ideas under consideration. Give players a reliable support route and close the loop when an issue is fixed. Do not use a content roadmap as a substitute for bug triage.
