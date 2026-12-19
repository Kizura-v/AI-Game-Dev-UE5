# Multiplayer

## Terminology
- Authority (system entitled to decide game state)
- Replication (synchronizing state across machines)
- Prediction (estimating state before confirmation)
- Reconciliation (correcting predicted state)
- RPC (Remote Procedure Call)
- Relevancy (which state a client needs)
- Matchmaking (grouping players into sessions)

## Technical architecture and implementation
Define server-owned state and validate requests; choose replication strategy and session lifecycle; profile bandwidth.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test loss, latency, reconnect, cheating boundaries and host departure.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.


## Scalability and capacity
See [NetworkingCapacity](../Technical/NetworkingCapacity.md) and [performance budgets](../Technical/Performance.md). Define design variables and measured workload limits before production.


## Core mechanic and design variation
Coordinate shared play.

| Variable | Alternatives |
|---|---|
| Hosting | listen, dedicated, peer |
| Session | match, persistent, instanced |
| Authority | server, distributed |
| Replication | snapshot, delta, events |
| Interest | distance, team, ownership |
| Progression | shared, personal |
| Join | drop-in, lobby, reconnect |

## Implementation implications and verification
See Technical/NetworkingCapacity.md; test clustering, loss and reconnect.
