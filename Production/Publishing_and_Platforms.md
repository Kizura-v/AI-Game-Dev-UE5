# Publishing and platforms

Store processes, requirements and review times change. Use this as a planning map, then verify the current official platform documentation before each submission.

## General publishing flow

1. Choose the actual platforms, regions, business model, ratings, languages and supported configurations.
2. Create product identities and reserve names where necessary; establish account permissions and legal/financial contacts.
3. Prepare store assets and metadata that accurately describe the current launch build.
4. Build a clean packaged candidate and install it through the distribution system.
5. Use platform test tracks or private branches before publishing to the default/public build.
6. Complete policy, age, privacy, signing and review requirements.
7. Release deliberately, verify public availability and monitor the initial update.

Do not assume a feature works because it runs in an editor. Store review and customer delivery use packaged products, platform services, metadata and entitlements.

## Steam release and updates

Steamworks uses separate store-presence and game-build readiness checklists. Typical planning steps:

- Register the app and configure app identity, depots, packages and team permissions.
- Prepare store page copy, capsules, screenshots, trailer, tags, supported languages, pricing and regional settings.
- Upload the candidate through SteamPipe and configure the default branch with a build that reviewers and users can actually download and launch.
- Test in a password-protected branch. Verify the build from a clean Steam install, with the same depots and packages used by the public product.
- Submit the store presence and product build for review with enough schedule buffer for corrections.
- At release, confirm the intended build and store package, publish the store changes and intentionally trigger release in Steamworks.

For patches, upload and test the new build on a private branch first. Verify update size, depots, packages, DLC dependencies, cloud saves, achievements and any launch options touched. Move the tested build to the default branch only when ready. SteamPipe can deliver changed chunks rather than requiring every customer to download the full game, but file layout still affects patch size. Announce updates and provide a focused place for player feedback.

Plan stable public branches and named test branches, access permissions, branch cleanup, rollback build retention and emergency patch ownership. Do not use a public beta branch as a substitute for a tested release candidate.

## Mobile release

Mobile is a product target, not a final packaging switch. Before production, validate touch controls, safe areas, aspect ratios, readable UI, battery/thermal behavior, memory, download size, interruptions, suspend/resume, low storage and the supported device/OS range.

### Apple App Store

- Create the App Store Connect record and use the correct signed build for the version.
- Complete store metadata, privacy information, age rating, screenshots, account/demo access and review notes.
- Test on compatible physical devices and document OS/device coverage.
- Submit the selected build and all required review information; plan for review corrections and manual or automatic release choice.
- Phased release is available for version updates and can be paused; it does not replace direct manual downloads or remove the need to monitor the update.

### Google Play

- Configure app signing and publish Android App Bundles through Play Console.
- Use internal, closed or open testing tracks before production as appropriate.
- Complete store listing, content rating, data safety, target API and policy requirements from the current Play Console guidance.
- Use a staged rollout for updates when gradual exposure is useful; staged rollouts apply to updates, not the first production release.
- Monitor crashes, reviews and device-specific problems, and halt or resume a rollout based on evidence.

### Multi-platform releases

Align feature parity, cross-play, identity, save compatibility, price, DLC entitlements, patch timing and version support before promising simultaneous launches. Store review delays can split player populations. Decide how to handle version mismatch, cross-platform save conflicts, entitlement checks and players who decline an update.

## Useful store-facing release artifacts

Maintain an approved product name and logo, key art, screenshots, trailer, short and long descriptions, feature list, controls, supported configurations, accessibility details, age/content answers, privacy disclosures, version notes and customer-support path. Marketing claims must match the build being submitted.
