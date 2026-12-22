# Release checklist

Tailor this checklist to the game's platform, business model and risk. Mark an item complete only when its owner can link evidence. Keep status explicit: not started, in progress, blocked, verified or waived with a recorded reason.

## 1. Product and scope

- [ ] Product brief, target player, core loop, platforms and business model are approved.
- [ ] Launch features are separated from post-launch candidates and rejected ideas.
- [ ] Every launch requirement has an owner, dependencies and acceptance evidence.
- [ ] Design, technical contracts, content catalogs and QA plan agree on scope.
- [ ] Online architecture and cross-platform commitments are resolved early, or the game explicitly ships offline/single-player.
- [ ] Supported hardware, operating systems, input devices, languages and accessibility targets are named.
- [ ] Release blockers and severity levels are agreed; known risks have owners and mitigations.

## 2. Production and content

- [ ] A representative vertical slice meets the quality target. Link [playtest findings](Playtesting.md) on feel, player choices, stopping & resuming where relevant, plus evidence that the next encounter is affordable.
- [ ] Content totals, variations, dependencies and final-state criteria are tracked.
- [ ] Asset and build pipelines can produce runtime-ready content repeatedly.
- [ ] Save schema, progression state, configuration and backward-compatibility strategy are documented.
- [ ] Tutorials, onboarding, settings, accessibility options and failure/retry paths are complete.
- [ ] Launch content is complete; held content is explicitly categorized as post-launch and is not needed to fulfill a marketed launch promise.
- [ ] The release has enough QA, performance, localization and certification capacity for the actual scope.

## 3. Quality and technical readiness

- [ ] Clean development, test and shipping builds can be reproduced from a pinned revision.
- [ ] Automated and manual smoke tests cover boot, main menu, first play, core loop, save/load, quit and recovery.
- [ ] Regression covers supported devices, graphics settings, display modes, input methods and upgrade paths.
- [ ] Save creation, corruption handling, migration, cloud conflicts and interrupted updates are tested where applicable.
- [ ] Performance is profiled on minimum and target hardware at worst-case gameplay load. Attach the [comparison record](../Technical/Optimization/Evidence.md) or equivalent evidence, including protected gameplay outcomes.
- [ ] Crashes, hangs, softlocks, missing content, severe exploits and progression loss are resolved or explicitly block release.
- [ ] Network paths, reconnects, latency, packet loss, disconnects, server failure and abuse cases are tested if multiplayer ships.
- [ ] Accessibility, localization, audio, UI scaling and legibility have been reviewed.

## 4. Store, legal and operations readiness

- [ ] Store page, screenshots, trailer, tags, age rating, description, pricing and regional availability are accurate.
- [ ] All third-party assets, plugins, music, voices, fonts, SDKs and middleware have documented rights and required attribution.
- [ ] Privacy policy, data collection, account/voice features and platform disclosures match actual behavior.
- [ ] Support/contact channel, known-issues page and refund/support policy are ready.
- [ ] Store submission requirements, review lead times, permissions, signing and build upload steps are confirmed against current platform documentation.
- [ ] Release notes, patch-note template, announcement assets and community moderation coverage are ready.
- [ ] Rollback, hotfix, save migration and post-release monitoring plans are tested.

## 5. Release candidate

- [ ] Version number, build ID, source revision and release owner are recorded.
- [ ] The exact candidate has been tested after packaging, not only in the editor.
- [ ] Fresh install, update install and previous-save upgrade paths pass.
- [ ] Store test branches/tracks use the same packaged content intended for release.
- [ ] The final release build is backed up and its upload is verified.
- [ ] No unresolved blocker or critical defect remains.
- [ ] Scope, quality, platform and support owners have signed off with linked evidence.

## 6. Release and first response

- [ ] Store listing and build are published with the intended release controls.
- [ ] Public install, first launch, save creation and the opening gameplay path are verified.
- [ ] Crash, performance, save, review and support signals are monitored.
- [ ] A triage owner can stop a rollout, revert a build or publish a hotfix where the platform supports it.
- [ ] Player communication states what changed, known issues and where to report problems.
- [ ] The team reviews early feedback and records fixes, product decisions and post-launch candidates.

## Release decision

Before release, record: accepted build and revision; target platforms; unresolved non-blockers; expected update/support capacity; emergency contacts; rollback path; and named signatories. A checklist is evidence of readiness review, not a substitute for judgment.
