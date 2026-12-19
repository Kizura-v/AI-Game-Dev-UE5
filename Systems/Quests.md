# Quests

## Terminology
Objective, prerequisite, branch, flag, journal, quest graph, fail state.

## Technical architecture and implementation
Represent objectives as state machines or graphs; subscribe to authoritative events; persist objective IDs (Identifiers) and branch decisions.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test out-of-order events, repeated triggers, branching and migration.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.


## Core mechanic and design variation
Provide objectives and track outcomes.

| Variable | Alternatives |
|---|---|
| Structure | linear, branching, open, procedural |
| Trigger | dialogue, discovery, event, schedule |
| Scope | personal, party, world |
| Failure | none, timed, irreversible |
| Rewards | fixed, choice, scaled |
| Repeat | once, daily, repeatable |

## Implementation implications and verification
Use stable objective IDs (Identifiers), event-driven progress and idempotent rewards.
