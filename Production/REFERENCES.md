# Production, release and live-product references

Checked 2026-12-21. Platform rules, API names, review steps and limits can change; recheck the official pages before shipping. References inform process; they do not decide a project's feature scope.

## Production planning and design

- [Creative Assembly — Game Development Process crib sheet](https://creative-assembly.s3.eu-west-1.amazonaws.com/inline-files/GameDevelopmentProcess_Cribsheet_v1.pdf) — studio-authored lifecycle overview from conception through release and post-release; includes GDD, prototype and long-term content considerations.
- [Production and release guides](README.md) — this repository's local GDD, release-gate and post-launch structure.

## Steam and online services

- [Steamworks Release Process](https://partner.steamgames.com/doc/store/releasing?language=english) — store-page and build checklists, reviews and manual release workflow.
- [Steamworks Review Process](https://partner.steamgames.com/doc/store/review_process) — build, depot and launch requirements.
- [Updating Your Game — Best Practices](https://partner.steamgames.com/doc/store/updates) — test branches, promoting builds and announcing updates.
- [Branches (Betas)](https://partner.steamgames.com/doc/store/application/branches?l=english&language=english) — default and test branch behavior.
- [SteamPipe: Uploading to Steam](https://partner.steamgames.com/doc/sdk/uploading?language=english) — content delivery, chunking and builds.
- [Steam Matchmaking and Lobbies](https://partner.steamgames.com/doc/features/multiplayer/matchmaking?language=english) — lobby discovery and session coordination.
- [Steam Networking](https://partner.steamgames.com/doc/features/multiplayer/networking?l=english&language=english) — message and connection APIs.
- [Steam Datagram Relay](https://partner.steamgames.com/doc/features/multiplayer/steamdatagramrelay?l=english&language=english) — relayed peer and dedicated-server traffic.

## Unreal Engine

- [Packaging Unreal Engine Projects](https://dev.epicgames.com/documentation/en-us/unreal-engine/packaging-your-project) — build, cook, stage, package and distribution concepts.
- [Setting Up Dedicated Servers in Unreal Engine](https://dev.epicgames.com/documentation/en-us/unreal-engine/setting-up-dedicated-servers-in-unreal-engine) — authoritative client/server model and dedicated server workflow. Match documentation to the project's pinned engine version.

## Mobile stores

- [Apple: Overview of publishing on the App Store](https://developer.apple.com/help/app-store-connect/manage-your-apps-availability/overview-of-publishing-your-app-on-the-app-store) — build selection, metadata, review and release options.
- [Apple: Submit an app](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-app) — metadata, build choice, review notes and submission.
- [Apple: Release a version update in phases](https://developer.apple.com/help/app-store-connect/update-your-app/release-a-version-update-in-phases) — phased release controls for updates.
- [Google Play: Prepare and roll out a release](https://support.google.com/googleplay/android-developer/answer/9859348?hl=en) — testing tracks and production releases.
- [Google Play: Staged rollouts](https://support.google.com/googleplay/android-developer/answer/6346149?hl=en-US-u-mu-fahrenhe) — gradual updates, monitoring, halt and resume.

## Public production examples

- [Supergiant Games: Hades v1.0 launch update](https://www.supergiantgames.com/blog/5/) — public example of Early Access players receiving a major 1.0 content update with detailed notes and follow-up monitoring. This is an Early Access-to-1.0 example, not evidence that monthly post-launch characters are easy to sustain.
- [Game Developer: How Hades changed Supergiant's production process](https://www.gamedeveloper.com/design/supergiant-s-fourth-outing-i-hades-i-introduces-a-more-mature-organized-dev-process) — interview discussion of planning and internal monthly milestones. Use it as one team's production example, not a universal cadence formula.
- [Hello Games: Foundation development update](https://www.nomanssky.com/2016/11/development-update-2/) — public post-launch update describing a substantial follow-up and continued patch work after launch. It illustrates support and communication, not a guaranteed business outcome.

Study each example for the product context, team capacity, update scope, testing and communication. Do not infer that one game's schedule, sales or architecture transfers to another.
