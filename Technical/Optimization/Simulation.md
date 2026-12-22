# Make the common operation cheap

[Optimization](README.md) · [Simulation tiers](../SimulationScaling.md) · [Timing captures](Profiling.md) · [Source notes](References.md)

A useful question for an artificial intelligence (AI) assistant is “Which fact is this loop trying to discover & who already knows when that fact changes?” Trace the writers first. Replacing a repeated check with a notification only works if every path that changes the answer sends one.

## Skip quiet time without losing consequences

In the [harbour example](../../Game-Dev-Guide.md#6-the-first-playable-night), the freezer removes one unit of warming per powered minute. A minute without cooling adds one. Warming can't fall below zero. Crossing **above** six permanently spoils the cargo. This is an invented game rule using whole simulation minutes.

Consider an unloaded dock starting at minute 0 with two units of warming. The crane takes power until minute 6. The freezer runs from minute 6 to minute 7.

| Minute | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Warming | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 7 |
| Spoiled | No | No | No | No | No | Yes | Yes | Yes |

At minute 10 the temperature would be back down to four. The load would **still** be spoiled. Sampling only the final temperature loses that history.

Store the last committed minute, warming, current cooling state, permanent spoil minute if any, and ordered future changes or an authoritative event history. A paused game advances zero simulation minutes. Split the interval at every change of power, location or rule. Resolve ties in the same order as the live simulation. Here the previous state applies up to the boundary, then we apply changes for the next interval.

The following Python example is a reproducible arithmetic check, independent of Unreal Engine. The slow version is the reference for this one rule. Each pair gives a duration and whether the cargo is cooling.

```python
from itertools import product

def advance(start, intervals, fast):
    minute, heat, spoiled_at = 0, start, None
    for duration, cooling in intervals:
        assert duration >= 0 and isinstance(duration, int)
        if fast:
            if cooling:
                heat = max(0, heat - duration)
            else:
                if spoiled_at is None and heat + duration > 6:
                    spoiled_at = minute + (7 - heat)
                heat += duration
            minute += duration
        else:
            for _ in range(duration):
                minute += 1
                heat = max(0, heat + (-1 if cooling else 1))
                if spoiled_at is None and heat > 6:
                    spoiled_at = minute
    return minute, heat, spoiled_at

assert advance(2, [(6, False), (4, True)], True) == (10, 4, 5)
assert advance(0, [(3, False), (1, True), (4, False)], True) == (8, 6, None)
options = list(product(range(9), (False, True)))
for start, a, b, c in product(range(7), options, options, options):
    case = [a, b, c]
    assert advance(start, case, True) == advance(start, case, False)
```

This checks all 40,824 three-interval combinations with initial warming from zero to six and durations from zero to eight. It assumes a fresh unspoiled load and no interactions during an interval. Runtime work in the fast version grows with the number of intervals. If power flips every minute, there’s little to skip.

**Where this shortcut breaks.** Suppose a spoiled load frees a truck immediately. At minute 5 another waiting job can take that truck. Computing the correct spoil minute at minute 10 is too late for the scheduler. Queue the minute-5 event when warming starts. Cancel or invalidate it if power returns sooner. Process consequences in time order before advancing dependent jobs. Save the queue or enough state to reconstruct it once. Verify reload exactly on the threshold, duplicate events, time jumps, multiple observers & stale jobs.

## Find nearby targets

A defence tower needs the nearest hostile inside its radius. A world scan per tower per frame is a useful reference for a test. First check whether the engine's existing collision query or project spatial index already serves this job.

1. Filter by faction, target state & collision channel before expensive line-of-sight tests. Use squared distance for a radius comparison with a nonnegative radius. Keep real distance for rules that require it.
2. If profiling justifies a grid, let r be search radius and w the positive cell width. Place a point target in cell `floor(position / cellWidth)` on each axis. Use floor for negative positions. Visit all cells intersecting the search bounds from `floor((x-r)/w)` through `floor((x+r)/w)` inclusive & likewise for other axes. A fixed nine-cell search can miss a large radius.
3. For large bodies, index every touched cell & deduplicate by stable identity or expand the search by a conservative size bound. Apply the real shape, range & visibility tests to candidates. Update on movement, teleport, team changes and removal.
4. If the rule is nearest **visible** enemy, order by distance with a stable tie-break, then test visibility until a valid one is found. Testing only the closest enemy fails when a wall blocks it. Measure sorting versus testing visibility as you scan.
5. Compare target identities against the simple reference over seeded layouts, borders, stacked floors, equal distances, fast movement & a crowded single cell. Track candidates, maintenance work, sight tests & time. A grid containing everyone in one bucket still has a crowd problem.

If enemies can cross the entire attack area between decisions, reduced frequency changes the game. Use an appropriate swept test, entry events or the original decision cadence. Never quietly let a distant enemy ignore a shot.

## Spread work without changing who wins

In Unreal Engine 5, Tick is recurring update work. Keep it where continuous input or motion needs it. Let a sleeping machine wake on inventory, power or schedule changes. A timer per object set to expire simultaneously still makes a burst.

For a road closure, mark the lane unavailable immediately. Use a reverse lookup from lane to dependent routes. Mark those routes stale & combine duplicate requests for the same vehicle and state revision. Calculate on immutable data where worker threads are safe. Commit through the game’s authority after checking vehicle identity, lane revision & request version again. A worker finishing late cannot reopen a closed road.

Track queue length, oldest job, average arrivals, completions & deadline misses. Reserve capacity for urgent work and age waiting jobs so they get a turn. One expensive indivisible job can exceed a time allowance. Break it into resumable steps or choose another algorithm. If outcomes must be reproducible, use stable ordering & deterministic simulation boundaries. Wall-clock budgets can schedule cosmetic work. They mustn't decide which player gets paid.

### When catching up makes you slower

A fixed simulation step advances the world by a consistent interval, even if drawing runs at a different rate. At 50 steps a second each step represents 20 milliseconds. A 100-millisecond stall can leave five steps due. At 12 milliseconds of processing per step those five consume another 60 milliseconds. More steps come due while you work. At 22 milliseconds per step the system can't catch up even with no rendering.

Reserve capacity & test a long stall. If the project caps catch-up work, specify how it handles the remainder. Retaining it adds latency. Dropping it loses simulation time. Slowing game time can be acceptable in a solo simulation and disastrous for a network deadline. Never discard authoritative events as a side effect of a frame cap. See [Fiedler’s timestep discussion](References.md#history-and-design).

## Reuse the result, the object or the layout?

| Signal in the trace | Change to try | Cost that comes with it | Regression check |
| --- | --- | --- | --- |
| Repeated searches with identical inputs | Cache by start, goal, vehicle constraints & road revision | Memory, invalidation, stale paths | Close a bridge, change truck clearance, reopen it |
| Many agents heading to one exit | Build a shared cost-to-go field and follow cheaper neighbours | Rebuild when costs change, local congestion still needs handling | Narrow gate, blocked exit & different traversal permissions |
| Many similar entities, little individual behaviour | Batch hot fields such as position & speed in contiguous storage. Compare existing actors with [Mass Entity](../SimulationScaling.md#mass-entity-and-massbattle-references) only if justified. | Conversion, bookkeeping & representation changes | Promote during combat, unload, restore & compare identities |
| Repeated spawn and destruction spikes | Bound a reuse pool by measured concurrent demand | Retained memory & reset work | Exhaust the pool. On reuse clear timers, attachments, delegates, velocity, collision, ownership & pending callbacks. |
| Active physics contacts dominate | Filter impossible collision pairs, simplify shapes & let settled props sleep | Shapes may change stacking or miss a hit | Wake on impact, sweep fast objects & replay a pile collapse |
| Recomputing an entire network after one edit | Mark dependent sections dirty, recompute once after a batch | Missing dependencies return stale results | Split a loop, reconnect it & compare against a full rebuild |

## The conveyor test

[Factorio’s belt article](References.md#history-and-design) suggests a useful test for any compression scheme. Write down what becomes harder to ask. With a run of equally moving items, storing gaps makes common motion cheap. Asking for item 792's exact position may require summing earlier gaps. If players frequently pick individual items anywhere along the belt, test the cost of those queries, insertions, jams, splits & joins. A cheap straight line can be an expensive factory.

For every representation change, compare starting inventory + accepted inputs − delivered outputs − explicit losses with the final inventory, including loads in transit. Also compare **identity, order, quality, event times & payments**. Two copies of one rare item and a missing common item can pass a count-only test.
