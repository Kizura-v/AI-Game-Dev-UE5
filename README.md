# AI (Artificial Intelligence) Game Development — Unreal Engine 5

Canonical cross-project library of specialist agent training, research, technical references and licensed source links. Project-specific locked decisions and runtime code remain in the game repository.

## Start here

**[The Game-Dev Guide](Game-Dev-Guide.md)** follows one small harbour from the first design decision to a player’s late-game save. Explore how hardware shaped games, [what players take away from a session](Game-Dev-Guide.md#what-did-i-get-out-of-playing-it) & how to build with an AI assistant. Use the [playtest sheet](Production/Playtesting.md) to check game feel, a complete loop & a representative vertical slice.

**[Optimization from the first design decision](Technical/Optimization/README.md)** turns the [feasibility gates](Technical/PerformancePlanning.md) into worked examples. Start with a workload, [capture a hitch](Technical/Optimization/Profiling.md), [compare simulation results](Technical/Optimization/Simulation.md) or [review a proposed fix](Technical/Optimization/Evidence.md). See the [annotated sources](Technical/Optimization/References.md) for the history & engine documentation.

## Shared terminology
[Game Development Terminology Masterlist](MASTERLIST.md) — concise cross-disciplinary definitions for developers and specialist agents. Consult it when writing briefs, design contracts and reviews; extend it when new terminology is needed. Terms are not mandatory features.

## Categories
- [Management](Management/README.md): Overseer, scheduling, model routing, QA (Quality Assurance) and provenance.
- [Production](Production/README.md): GDD (Game Design Document), product scope, release gates, publishing, multiplayer shipping and post-launch updates.
- [Art](Art/README.md): visual fundamentals, 16 styles, PBR (Physically Based Rendering) textures, pipeline, readability and technical budgets.
- [World](World/README.md): terrain, geology, ecology, resources, settlements.
- [Models](Models/README.md): component-first blueprinting, anatomy, creatures, ecology, architecture, modular/bespoke assets, vehicles and physics-ready modeling.
- [Animation](Animation/README.md): rigs, animation, IK (Inverse Kinematics), locomotion and machine motion.
- [Gameplay](Gameplay/README.md): interaction, combat and quests.
- [Factory](Factory/README.md): optional automation and production systems.
- [AI](AI/README.md): in-game AI and navigation.
- [Technical](Technical/README.md): persistence, multiplayer, performance, testing and tools.
- [UI/UX](UI/README.md): User Interface (UI), User Experience (UX), player research, interaction design, menus, accessibility and onboarding.
- [Audio](Audio/README.md): Music, SFX (Sound Effects), Voices, Ambience and implementation.
- [Video](Video/README.md): Cutscenes, Trailers, Cinematics and Cameras.
- [Pictures](Pictures/README.md): References, Icons, Screenshots, Concepts and licensing.

Every guide should define fundamentals for beginners and include a component blueprint, technical terms, interfaces/dependencies, reference sources, production method, failure modes and acceptance evidence. Study and licensing status must be explicit. Linked sources are not proof they were studied.

## Getting started
Read [Overseer-AI.md](Overseer-AI.md) for the orchestration configuration, then select the relevant specialist guides. For product definition through launch and post-launch support, start with [Production](Production/README.md). Pin the installed UE5 (Unreal Engine 5) version, target platforms, project architecture and available AI tools before implementation. These guides are reference material, not a runnable game or an agent runtime. Engine-independent principles remain useful; validate engine-specific features against the installed version.

## Specialist technical handbooks
- [Art](Art/TECHNICAL.md)
- [Models](Models/TECHNICAL.md)
- [World](World/TECHNICAL.md)
- [Animation](Animation/TECHNICAL.md)
- [Gameplay](Gameplay/TECHNICAL.md)
- [Factory](Factory/TECHNICAL.md)
- [AI](AI/TECHNICAL.md)
- [Technical](Technical/TECHNICAL.md)
- [UI/UX](UI/TECHNICAL.md)
- [Audio](Audio/TECHNICAL.md)
- [Video](Video/TECHNICAL.md)
- [Pictures](Pictures/TECHNICAL.md)
- [Management](Management/TECHNICAL.md)


## Game taxonomy and reusable systems
- [Genres and game types](Genres/README.md)
- [Reusable gameplay systems](Systems/README.md)
- [Visual styles and presentation](Styles/README.md)

Select genre and format, compose reusable systems, then route work to specialist disciplines. Factory is an optional genre-specific production domain, not a universal requirement.


## Terminology convention
Expand abbreviations on first use in every standalone document and in genre catalog labels (e.g. MOBA (Multiplayer Online Battle Arena)). Define unfamiliar terms in plain language at first use or in a local glossary. Preserve exact API identifiers, filenames, URLs and code. Use the [master terminology](MASTERLIST.md) for shared definitions.
