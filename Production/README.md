# Production and shipping

This category covers the product work around a game: defining scope, creating useful design documents, building toward release, publishing on stores, shipping multiplayer, maintaining patches and planning expansions.

These guides are reusable references. Each game repository remains authoritative for its own feature locks, platform choices, release dates and implementation status. A checklist is a control mechanism, not proof of completion.

## Guides

- [GDD and product scope](GDD_and_Scope.md) — define the product, design contract, technical decisions, content, risks and acceptance evidence.
- [Playtesting a feature, a loop & a vertical slice](Playtesting.md) — test game feel, reward choices, satisfying stopping points & returning to a longer experience.
- [Release checklist](Release_Checklist.md) — plan gates from feasibility through release and first-week support.
- [Publishing and platforms](Publishing_and_Platforms.md) — Steam, SteamPipe updates, Apple App Store, Google Play and cross-platform readiness.
- [Multiplayer shipping](Multiplayer_Shipping.md) — make networking, session, operations and support decisions early enough to avoid expensive retrofits.
- [Post-launch and expansions](Postlaunch_and_Expansions.md) — patch pipelines, live support, update cadence, content reserve and expansion planning.
- [References and examples](REFERENCES.md) — official platform and engine documentation plus public production examples.

## Recommended order

1. Choose the player experience & core loop. Play the smallest version that can test why someone would care. Include any platform or online behaviour essential to that test.
2. Set target hardware, frame rate, memory reserve, developer time & tool constraints. Check expensive assumptions before expanding scope.
3. Write the brief and build the living design document, system contracts, risks & acceptance criteria. Lock platform and online requirements before the architecture hardens.
4. Test a representative vertical slice with intended players. Measure the cost of making another encounter. Use the results to build the release checklist and content matrix.
5. Build the content pipeline and release process before the first store submission.
6. Plan support and future updates as part of production, while keeping launch promises separate from post-launch content.

## Completion language

Track design, authored content, implementation, integration, verification, regression, polish and packaged release separately. “Documented” means the plan exists. “Implemented” means it works in the product. “Release-ready” means it passed the chosen platform and project gates.
