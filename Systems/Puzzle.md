# Puzzle

## Terminology
Constraint, state space, solvability, hint, undo, reset.

## Technical architecture and implementation
Define legal moves and goal predicates; separate puzzle state from visuals; use solver or authored validation where feasible.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test unsolvable states, undo, reset and alternative solutions.

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
