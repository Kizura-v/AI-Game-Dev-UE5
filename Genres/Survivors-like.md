# Survivor-like / Horde-survival action roguelite

**Document type:** Reusable genre and production reference  
**Status:** Design guidance, not a runtime-tested implementation  
**Research snapshot:** 2026-12-20

## Definition

A survivors-like is a run-based action game built around sustained or staged enemy pressure, active survival, and meaningful growth during a run. The player repeatedly defeats or avoids threats, gathers resources or experience, chooses upgrades, and tries to reach a run goal, boss, extraction point or high-score limit.

The genre does not require a top-down camera, automatic attacks, a specific run duration, a particular number of weapons, or a fixed wave structure. Some games automate attacks so movement and build choices dominate; others require aiming and deliberate attacks. A third-person game can use the same horde and run-progression structure while keeping combat fully player-controlled.

“Bullet heaven” often describes a related style where the player's growing attacks fill the screen and enemy projectiles or attack zones create avoidance pressure. Use it as a useful descriptor, not as a required system.

## Genre loop

A common loop is:

1. Enter a run with a character, weapon or planned build.
2. Survive a growing set of enemies while pursuing XP, materials, objectives or position.
3. Choose upgrades that change damage, reach, control, defense, movement or resource use.
4. Meet a stronger encounter, elite, miniboss or boss.
5. Win, die, extract or continue into a harder stage.
6. Convert the outcome into unlocks, mastery progress, resources or a new build opportunity.

The interesting decisions come from the interaction between combat pressure, the build the player planned, the upgrade offers that appear, and the timing of the run's risks. A high level or large damage number is not a substitute for meaningful combat and build decisions.

## Genre variants and useful mode families

| Mode family | Main experience | Design questions |
|---|---|---|
| Finite survival / objective run | Survive or complete objectives, then defeat a final threat or reach an exit | What ends the run? Can the player control its pace? |
| Endless | Continue through escalating encounter cycles | Does escalation ask for new decisions, or only raise health and damage? Can the player bank a win and continue? |
| Boss rush / gauntlet | Consecutive boss encounters with short recovery or build choices | Do bosses test different movement and build skills? Is recovery fair? |
| Time trial | Complete a fixed objective efficiently | Are seed, encounter schedule and rewards fixed enough for comparison? |
| Daily / weekly challenge | Shared character, seed and visible modifiers | Can everyone enter? Are scores reproducible and rewards nonexclusive? |
| Holdout / defense | Protect a location, objective or structure through authored waves | Does defending change movement and target priority, or just encourage standing still? |
| Hunt / contract | Locate and defeat a marked elite or boss amid other threats | Can the target be found and understood without a minimap-only search? |
| Expedition / cash-out | Choose whether to leave with earned rewards or continue into riskier stages | Is the banked reward clear before the player commits? |

A mode is valuable when it changes decisions, pacing or encounter composition. Reuse the same combat, enemy roles, progression and authoring tools where possible. Time trials and daily challenges can be rulesets layered over a proven core run rather than separate content pipelines.

## Enemy role design

Define enemy roles by pressure and counterplay before producing a large bestiary. Roles help the player read a crowd and decide what to attack, where to move and which skill to spend.

| Role | Pressure | Readable player response |
|---|---|---|
| Swarm unit | Crowds space and punishes being surrounded | Clear a path, reposition, use area control |
| Chaser / flanker | Approaches quickly or attacks from the side | Turn, dodge, interrupt, or create distance |
| Ranged attacker | Fires a projectile, lobs an attack or marks a zone | Move, close distance, block or use cover |
| Area denier | Temporarily closes a lane or section of ground | Leave the marked space or use a defensive skill |
| Guard / bulwark | Protects itself or another enemy from frontal attacks | Heavy attack, flank, interrupt or switch target |
| Support / summoner | Heals, buffs or creates additional threats | Find the source, understand its effect and interrupt or prioritize it |
| Elite | Stronger enemy with a distinct mechanic or mixed role | Commit resources, focus it or route around it |
| Boss | Uses authored patterns, phase changes or arena control | Read attack tells, position and respond during recovery windows |

An enemy should have a clear silhouette or movement cue, an attack tell, a primary pressure behavior and at least one fair counter. Do not make ordinary mobs into damage sponges or require precision headshots in a dense crowd. Color can reinforce a role but should not be its only signal.

Introduce roles separately, then combine familiar ones. Keep simultaneous high-damage warnings limited enough that the player can identify a safe answer. A boss mechanic should remain readable while ordinary enemies and visual effects are present.

## Third-person melee and vertical enemy access

In a 3D game with melee-only characters, flying enemies should create approach and swarm pressure rather than stay out of reach and fire projectiles. Make every flying attack close-range: the enemy approaches, dives or lands into a clearly telegraphed melee window, then exposes a counter or recovery window. Do not combine ranged fire with flight while the enemy remains outside melee reach. A boss may use a grounded ranged phase, but its airborne attacks must still commit into melee reach.

Validate encounter recipes with the most reach-limited melee character. Check attack reach, height, approach path, lock-on or targeting behavior, collision, camera framing and boss recovery windows. A safe-looking ground lane is not sufficient if the threat cannot be reached or answered.

## Wave and encounter composition

A wave director should author the order, density, mix and timing of threats, not simply increase a global enemy-health multiplier. Use a compact recipe such as:

- wave or time window;
- enemy role counts or spawn budget;
- entry directions and spawn lanes;
- delay or burst pattern;
- elite / miniboss milestone;
- optional modifier;
- completion and reward rule.

Teach a threat before combining it with others. Mix role families to create target-priority decisions: for example, a guard holding a lane while ranged attackers mark the ground and swarm units close in. Leave a reliable route through the pressure. Avoid stacking unrelated attacks that require rapid input combinations.

Milestones can include a miniboss, a new enemy variant, an objective, a reward chest, a hazard or a boss gate. Make the event visible in the world and in the HUD. Do not make every milestone a reward stop that freezes the fight; use pauses only when they make a deliberate build or recovery choice easier to understand.

## Run builds, randomness and meta progression

Keep run progression distinct from persistent progression.

- **Meta progression** should unlock choices, characters, weapons, challenge options or cosmetic goals. Avoid making early characters dependent on a large permanent stat grind.
- **Run progression** should create build identity through a limited number of understandable choices and visible changes.
- A pre-run setup can let players select an eligible pool or plan. Random offers then decide which synergies actually appear.
- Make offer eligibility phase-aware. Once a skill or slot is complete, do not keep showing dead choices.
- Use several upgrade axes, not damage alone: attack pattern, area control, defense, movement, resource efficiency, cooldown, status and skill interaction.
- Let rarity change an effect or open a synergy when possible. A rare number increase alone is not a strong build story.
- Keep core unlocks deterministic. Use random earned rewards for surprise and variety, with duplicate conversion or a collection track to preserve progress.
- If the player stakes a resource for a better chance, disclose the stake and the relevant odds before the choice. Never use a fake near-miss reveal or sell paid random rolls as progression.

Use isolated random streams for enemy schedules, upgrade offers, loot and cosmetic variation. A fixed seed should reproduce all gameplay-relevant randomness, not only the initial enemy wave.

## Challenge and accessibility

A satisfying run is a sequence of understandable risks, not an attention test. Challenge can come from enemy composition, resource pressure, build trade-offs, objective routes and attack commitment.

For the intended audience:

- Telegraph important attacks in time, shape, sound and arena contrast.
- Make common mistakes recoverable; let skilled timing and target choice improve a run without requiring frame-perfect inputs.
- Avoid requiring precise mouse flicks, high APM (actions per minute) or simultaneous unrelated button presses for standard completion.
- Show whether an enemy is approaching, attacking, protected, charging or recovering.
- Keep upgrade text and outcome feedback concise enough to read during a run.
- Put stronger execution and planning in optional difficulties, mutators, score targets or challenge modes.
- Test with players who have not studied the build system. Record where they look, which attack they miss and what they thought caused damage.

“Luck may create an exceptional run” is compatible with “baseline success is achievable with sensible choices.” The latter is essential when a run asks players to invest time.

## UE5 system composition

This guide composes shared systems; it does not prescribe a single engine architecture.

| Responsibility | Reusable system / owner | Genre-specific contract |
|---|---|---|
| Attacks and damage | [Combat](../Systems/Combat.md) | Define how weapon attacks, active skills, enemy attacks, hit reactions and crowd collision resolve |
| Character and run growth | [Progression](../Systems/Progression.md) | Separate persistent unlock state from the current run build; define level/card eligibility and caps |
| Seeds and reward offers | [Randomness](../Systems/Randomness.md) | Isolate gameplay random streams; make challenge seeds reproducible |
| Daily rotations | [LiveOps](../Systems/LiveOps.md) | Define rotation time zone, fallback behavior, service outage behavior and reward eligibility |
| Enemy decisions and navigation | [AI handbook](../AI/TECHNICAL.md) | Keep ordinary enemy behavior bounded; use shared crowd navigation only when profiling justifies it |
| Capacity and frame budgets | [Performance](../Technical/Performance.md) and [Performance planning](../Technical/PerformancePlanning.md) | Measure peak density, boss-plus-add encounters, effects, target selection, animation and spawn bursts |

A practical data model separates:

1. **Mode definition:** arena, run length, seed policy, wave recipe, modifiers, scoring, progression eligibility and end conditions.
2. **Encounter recipe:** role mix, counts, spawn lanes, timing, elite or boss event and completion condition.
3. **Enemy role definition:** movement, attack pattern, threat class, tells, responses, effects and reward band.
4. **Run state:** current wave, encounter state, player build, objective state, reward eligibility and random streams.
5. **Result record:** win/death/extract reason, character, seed, score, selected build, defeated milestones and earned progress.

Separate authoring data from runtime state and presentation. Use data assets or tables for content where they help designers tune values; use C++ or Blueprint based on measured complexity, team workflow and engine integration. A mode should not duplicate an entire wave, boss or card system to change a few rules.

## Dense-enemy performance

Do not set an enemy-count target from genre screenshots or actor-count folklore. Establish platform and frame budgets, then measure representative encounters in packaged builds.

Track, at minimum:

- spawned, alive, visible, simulated and colliding enemy counts;
- spawn/despawn burst sizes and memory peaks;
- AI decision and target-selection frequency;
- navigation and crowd-avoidance work;
- skeletal animation and shadow cost;
- collision and hit-query cost;
- Niagara / VFX particle count, overdraw and screen coverage;
- CPU and GPU frame-time percentiles during the worst wave and boss sequence.

Possible tools include instancing, pooling, staggered decisions, reduced animation, simplified collision, spatial queries, Mass Entity or aggregated distant state. They are options, not automatic requirements. Profile first; preserve combat collision, attack tells and target readability when scaling down simulation or effects.

## Production workflow

1. Pin camera, controls, target hardware, platform, frame-rate target and expected enemy density.
2. Prototype one player build and a small set of roles before producing many enemies or characters.
3. Create a small encounter recipe set that tests isolated roles and combinations.
4. Add one mode loop end to end, including failure, restart, result and persistence.
5. Measure player comprehension, deaths, invalid/unused upgrades, build variety, run duration and performance spikes.
6. Add another mode only when it creates a distinct decision or can reuse the tested core rules.
7. Preserve source licenses and original design boundaries. Competitor games are for study; do not reuse their art, audio, code, names or proprietary data.
8. Record authored, integrated, tested and accepted states separately. These patterns are guidance until a project proves them in its target build.

## References and evidence

Official developer/store sources support the observations below. Design recommendations are inferences and should be playtested.

- [Jotunnslayer: Hordes of Hel — Steam](https://store.steampowered.com/app/2820820/Jotunnslayer_Hordes_of_Hel/) — official overview: waves, objectives, boss encounters, meta progression and character builds.
- [Jotunnslayer developer blog: Svartalfheim monsters and objectives](https://store.steampowered.com/news/posts/?enddate=1746626893&feed=steam_community_announcements) — official notes naming flyers, spitters, goblins, trolls and a new boss.
- [Soulstone Survivors — official site](https://www.soulstonesurvivors.com/) — official skills, bosses, progression and multiple modes overview.
- [Soulstone Survivors update notes](https://store.steampowered.com/news/posts/?enddate=1711645491&feed=steam_community_announcements) — official notes on optional curses, danger levels, elite pressure and Overlord Arena.
- [Vampire Survivors — Steam](https://store.steampowered.com/app/1794680/Vampire_Survivors/) — official time-survival description, simple control framing and run-funded upgrades.
- [Brotato — Steam](https://store.steampowered.com/app/1942280/Brotato/) — official game page for short wave, character and build reference.
- [Halls of Torment — Steam](https://store.steampowered.com/app/2218750/halls_of_torment/) — quest and boss progression reference.
- [The Soulstone Survivors Fandom wiki](https://soulstone-survivors.fandom.com/wiki/Soulstone_Survivors_Wiki) — community reference; not an authoritative source for design claims.

The sources provide examples, not a canonical genre ruleset. This guide contains no runtime-verified implementation.