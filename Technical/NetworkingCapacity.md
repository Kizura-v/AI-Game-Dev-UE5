# Multiplayer replication and server capacity

The [crowded battle example](Optimization/Residency.md#when-everyone-meets-at-the-gate) works through recipient growth, tracing, dormancy & competing claims on one reward.

## Fundamentals
Authority determines who may change game state. Replication distributes relevant state to clients. RPC (Remote Procedure Call) requests or communicates events across machines; validate client requests. RTT (Round-Trip Time) is network travel time for a request and response. Jitter is variation in delay; packet loss is missing traffic. Server tick rate is simulation updates per second, distinct from client FPS (Frames Per Second).

## Design variables
| Variable | Alternatives |
|---|---|
| Hosting | Listen server, dedicated server, peer-to-peer with explicit authority |
| World model | Session, persistent shard, instanced zone, distributed simulation |
| Replication | Relevant actors, prioritized updates, delta changes, event messages |
| Interest management | Distance, visibility, team, ownership, zone, gameplay relevance |
| Responsiveness | Client prediction, interpolation, reconciliation, bounded lag compensation |
| Update frequency | Fixed, adaptive, dormant, event-driven |
| Persistence | Local save, authoritative database, snapshots and change journal |
| Scaling | Vertical resources, more independent instances, sharding, carefully designed cross-server handoffs |

Replication is not broadcasting every actor to every client every frame. Use relevancy, dormancy (suppress updates for unchanged state), prioritization and bandwidth budgets. In UE5 evaluate built-in replication, Replication Graph or Iris according to installed version and compatibility; do not assume they can be combined arbitrarily. Client prediction improves responsiveness but server validates outcomes; interpolation smooths remote movement; reconciliation corrects prediction errors. Never rely on client visibility to determine whether authoritative gameplay exists.

## Capacity planning
CCU (Concurrent Users) is simultaneous connected users; distinguish per-instance players, regional population and total service CCU. A 30 Hz server has about 33.3 ms per simulation tick; budget CPU, memory, bandwidth, persistence writes and headroom. Approximate outgoing payload per client as relevant entities × updates per second × average bytes per update, plus events and protocol overhead. Example: 200 entities × 10 Hz × 40 bytes = 80,000 bytes/s per client before overhead; 50 clients = 4 MB/s aggregate payload. Actual replication varies with changes, compression and relevancy. Player clustering can increase costs disproportionately.

Test representative bots and real clients at increasing counts, dispersed and clustered, with combat, construction, inventory and reconnect bursts. Track server tick percentiles, backlog, bandwidth, memory, database latency, errors and client correction rates. Soak test sustained load. Set admission limits based on measured worst-case headroom; queue or reject excess sessions gracefully. Sharding increases total capacity but does not automatically improve a single crowded instance.

## Single-player versus persistent multiplayer
Single-player may pause distant AI, approximate production, spawn encounters on demand and skip unseen animation. Multiplayer can use the same abstractions when they preserve shared authoritative rules and all relevant players' interests. A live service is an operational model, not necessarily a multiplayer simulation. Persistent worlds require explicit offline progression, clock, ownership and conflict policies. Never silently discard state when the last player leaves a region.

## Verification
Use network emulation for latency, jitter and loss; test join-in-progress, disconnect, reconnect, duplicate requests, server restart, simultaneous interactions, relevancy boundaries and cheating attempts. Record measured capacity, not advertised engine limits.

## References
[Unreal Engine documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) — consult installed-version documentation for named tools. Guidance and illustrative calculations are not runtime benchmarks.
