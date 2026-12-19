# Economy

## Terminology
Currency, faucet, sink, inflation, crafting, exchange, scarcity, price elasticity.

## Technical architecture and implementation
Model resource ledgers and transactions; define production and consumption rates; simulate long-run balance before tuning prices.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test conservation, exploits, negative balances and bottlenecks.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.


## Core mechanic and design variation
Allocate scarce resources through exchange.

| Variable | Alternatives |
|---|---|
| Prices | fixed, dynamic, negotiated |
| Currency | single, multiple, barter |
| Markets | NPC (Non-Player Character), player, auction |
| Supply | finite, renewable, generated |
| Sinks | tax, upkeep, crafting, decay |
| Ownership | personal, faction, shared |

## Implementation implications and verification
Use atomic transactions, conservation and audit records; test inflation, exploits and concurrent purchases.
