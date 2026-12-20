# LiveOps (Live Operations)

## Terminology
Season, event, entitlement, feature flag, telemetry, content rotation.

## Technical architecture and implementation
Version remote configuration and validate entitlements; minimize collected data; provide rollback and offline behavior.

## Production contract
Specify rules, state ownership, data schemas, inputs, outputs, failure states, persistence and presentation interfaces before implementation. Pin engine version and platform; select C++ or Blueprint according to measured requirements.

## Verification
Test expired events, clock skew, privacy and service outages.

## Rotating challenge application

A daily challenge should define one authoritative rotation boundary and time zone, character, gameplay seed, modifiers, scoring version and reward rules. Show those rules before entry. Specify a fallback when services are unavailable or the local clock changes; do not let an outage erase a completed result. Avoid requiring a daily streak or making essential unlocks exclusive to a short time window.

When equal leaderboard comparison matters, make the seed reproduce wave, boss and upgrade randomness. Use a temporary character trial when the featured character is not unlocked. For genre-specific challenge design, see [Survivor-like / Horde-survival action roguelite](../Genres/Survivors-like.md).

## References
[UE5 documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/) · [Master terminology](../MASTERLIST.md) · [Genre taxonomy](../Genres/README.md). Procedures are design guidance, not runtime-tested implementations.
