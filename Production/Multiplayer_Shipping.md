# Multiplayer shipping

A multiplayer checkbox in a design doc is not an architecture. Decide the player promise, authority model, session lifecycle and operating cost before content production depends on them. If the game will be single-player, state that explicitly and keep future online support out of the launch scope until justified.

## Choose a topology

| Model | Fits | Main costs and risks |
|---|---|---|
| Local co-op | Players share one device and simulation | Split-screen/UI constraints, input assignment, local performance and one-session persistence |
| Peer host or listen server | Small casual groups, low infrastructure burden | Host advantage, host disconnect, NAT/relay dependencies and trust/cheat limits |
| Dedicated server | Competitive fairness, persistent worlds, central simulation | Hosting cost, operations, scaling, deployment, monitoring, security and support |
| Asynchronous online | Leaderboards, ghosts, shared builds or challenges | Account identity, validation, privacy, service uptime, moderation and cheating around submitted data |

The right choice follows the game. A listen server can suit casual co-op; server authority is usually preferable when fairness or persistent state matters. Prototype the highest-risk path before the project depends on it.

## Lock the network contract

Write down:

- Who owns authoritative gameplay state, progression, rewards, matchmaking and persistent records.
- What clients predict locally and how correction, latency and reconciliation are shown.
- Session discovery, invite, join-in-progress, host migration, reconnect, leave and failure behavior.
- Network tick/update rates, payload budgets, interest management, replication scope and bandwidth targets.
- Compatibility rules for client, server, data and protocol versions during patches.
- Account identity, cross-play, entitlements, region selection, parental/privacy constraints and user-generated content.
- Authentication, server authorization, rate limiting, abuse reporting, bans, anti-cheat scope and recovery.
- Dedicated server region, hosting provider, cost model, scaling policy, monitoring and incident ownership.

Steam lobbies provide discovery and session coordination; they are not a gameplay transport. Pair them with an appropriate networking API or engine transport. Unreal's dedicated-server model uses an authoritative server with clients receiving replicated state; a dedicated server is one topology, not a requirement for every game.

## Prototype failure cases

A multiplayer vertical slice should exercise a real packaged client/server path and cover:

- Invite, find, create, join, ready, launch and return-to-lobby.
- Loss of host, server restart, player disconnect, reconnect and join-in-progress rules.
- Latency, jitter, packet loss, NAT restrictions, full sessions and version mismatch.
- Stale or malicious client requests, reward duplication, invalid state and moderation/report paths.
- Cross-platform identities, platform service outage, entitlement mismatch and voice/chat permissions where included.
- Server CPU, memory, bandwidth, startup, shutdown, patching and rollback.

Measure the worst-case session with representative content. A local LAN test does not validate internet behavior, regional latency or service failure.

## Release and operations gate

- [ ] Network topology and player promise are decided before content depends on online features.
- [ ] Public APIs, platform SDKs, service contracts, data handling and licenses are reviewed.
- [ ] Session, disconnect, reconnect, save authority and version compatibility are implemented.
- [ ] Abuse, cheating, privacy, moderation and support cases are covered.
- [ ] Load tests and cost forecasts match the expected launch population and peak concurrency.
- [ ] Monitoring, alerting, incident ownership, backups, deployment and rollback are rehearsed.
- [ ] A public outage/status channel and player communication process are ready.

For Unreal setup, read the current Epic networking and dedicated-server documentation for the installed engine version. For Steam, verify what the selected Steamworks lobby and networking APIs do separately; do not treat a lobby as the server.
