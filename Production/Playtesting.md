# Playtesting a feature, a loop & a vertical slice

[Game-Dev Guide](../Game-Dev-Guide.md#how-small-can-the-test-be) · [Product brief](GDD_and_Scope.md) · [Interface testing](../UI/TECHNICAL.md#ux-acceptance-evidence) · [Performance evidence](../Technical/Optimization/Evidence.md)

What would make you change your mind about building the rest of this feature? Decide that while the test is still cheap.

## Pick the question

| Test | Smallest useful build | What to watch | What remains open |
| --- | --- | --- | --- |
| Functional check | One lift, a cancelled job & a reload | Load identity, position, payment & failure handling | Whether anyone enjoys operating it |
| Game feel | One controllable crane with representative input, camera, motion & feedback | When the player recognises an accepted order, stops precisely or recovers from a miss | Whether the action stays interesting across a shift |
| Playable loop | One winnable shift, a meaningful loss, a choice & a fast reset | What they change on the next attempt and why, or why they’re satisfied stopping | Whether the final presentation works & the content can be produced affordably |
| Vertical slice | One complete section at intended quality in a packaged build, including the way out | Does the intended player experience survive real controls, art, sound, decisions, performance, failure & recovery? | Long-term pacing, variety & cost at full scale |
| Return session | A real earlier decision, saved consequences & a later encounter | What they remember, how they reorient & what they do with the consequence | Whether that interest holds over an entire campaign |

Use the existing project systems wherever possible. A temporary fixture can stage the problem. Document any shortcut that bypasses behaviour you intend to claim. A staged late-game save tests how late abilities feel. It can’t tell you whether earning them was worth the trip.

## Set up a test you can run on your own

1. **Write the intended result in the player’s words.** “I got the last crate aboard because I worked out when to cut the power.” Keep this sentence away from the tester. It’s your prediction.
2. **Choose the audience.** Record relevant genre experience, device, control familiarity & access needs. Someone who likes uninterrupted building may value different things from someone who enjoys short score attacks. Keep those reactions distinguishable.
3. **Play it yourself.** Start cold, deliberately fail, recover, stop & resume. Remove developer shortcuts from the normal path. Fix blockers that would prevent anyone reaching the decision. Record what you already knew.
4. **Prepare a repeatable start.** Record build, map, save, seed, settings, control device & time available. Use a quick reset. For a comparison, vary one thing. Let some people try the second version first to expose learning effects. Use fresh players for first impressions.
5. **Hand over the controls.** Tell the player the game is being tested, they can stop whenever they like & what you intend to record. Ask permission before recording. Give only the goal the shipped game would supply. Log any help and when it happened. Avoid talking over a scene whose timing or mood matters.
6. **Watch through the exit.** Can they pause, tell what is saved, leave satisfied & find their place again? If you asked for another run, label it prompted. A scheduled return lets you study recall. It says little about whether they would have come back on their own.
7. **Ask about specific moments afterward.** “What were you trying to do there?” “What did you expect when you pressed it?” “What made that a good place to stop?” “What, if anything, would you try differently?” Record their words separately from your explanation.

One session can reveal a concrete failure. It cannot establish how common that failure is. Look for repeated patterns with relevant players and preserve disagreements. Set the decision criteria for this game before interpreting results.

## Three small experiments

### Can the player feel the weight?

Keep the same half-second delay before lift-off. Compare a silent delay with an immediate brake sound, cable tension & motor response. The first comparison tests that feedback package as a whole. If it helps, separate sound from motion in the next pass.

Record order accepted, first visible or audible response, lift-off, repeated input, cancellation & placement error. In Unreal Engine 5, use the existing event log or [timing bookmarks](../Technical/Optimization/Profiling.md#2-record-only-what-you-need) to distinguish a late simulation update from delayed presentation. Engine events alone can't tell you when somebody noticed. Ask the player. Check the same lift with sound off, reduced motion & the intended camera distance.

### Is the next upgrade interesting?

Give the player a short encounter before & after one upgrade choice. Keep the enemies and spawn pattern comparable. In one version offer a damage increase. In another offer an attack that spreads when enemies cluster. Check the actual difficulty of both versions. A much easier encounter confounds the comparison.

Watch whether they change their route, seek a crowd, take a risk or start planning around a second item. Ask how they chose & when they first noticed the effect. If they always choose the gold border, try the same choice with identical presentation. If they enjoy the big hit without changing tactics, decide whether raw power was the intended pleasure. A simple reward can do that job well.

Test the end of a run as carefully as the first upgrade. Make the result, retained unlocks, reset rules & exit clear. Ask about the point at which the player felt finished. An immediate restart can mean curiosity, frustration or uncertainty about whether the result was saved.

### Does yesterday matter today?

Let a driver help with an early delivery. Offer a useful improvement that occupies her usual parking space. Save the actual choice. On the next visit, show how the route changed. On a later shift let the driver arrive on foot.

First observe what the player does without a prompt. Then ask what they noticed & what they expected to happen. Distinguish recognising the driver, remembering the decision, understanding its effect & caring about the person. Check both save branches and whether the normal journal or schedule helps after time away. Run a separate test with a preloaded save if you only need to check navigation or scene readability.

## Decide before multiplying the content

| Finding | Next action |
| --- | --- |
| The action fails or the cue is missed | Fix the blocker & repeat. Leave the enjoyment question open. |
| They understand the choice but it rarely changes anything they value | Change the consequence or remove a redundant option. Test a contrasting situation. |
| They enjoy the action but resent repeating it | Adjust frequency, pacing or automation. Keep deliberate mastery where it’s the main appeal. |
| They stop satisfied after one run | Count that as supporting evidence if a complete short session was the goal. |
| They want to return but can’t recover what happened | Improve the save, journal or visual reminder. Retest after a gap. |
| The experience lands but took unsustainable effort to build | Make a second variation with the same tools. Measure authoring, integration, review & rework before expanding. |
| They understand it, have a fair chance to use it & consistently prefer the game without it | Compare with the feature removed. Simplify, shelve or cut it if it contributes too little. Preserve the evidence. |

Check both player experience & production feasibility at the vertical slice review. Link observed play, representative performance captures and the cost of producing another encounter. Keep unresolved campaign or full-scale claims open. A good first encounter earns another test.

## Copy into the game repository

```text
Feature / build / owner / test date
Target audience and session context
Expected action / experience during play / takeaway afterward
Smallest test / deliberately missing pieces / decision this will inform
Starting save, scenario, input, settings and comparison order
Evidence that would support the idea / evidence that would change it

Participant code, prior familiarity and recording permission
Time or event / observed action / direct words / assistance provided
What changed after a success, failure or upgrade?
Where did they stop, what persisted and why did they leave?
Return prompted or voluntary / what they recalled or needed help with
Interpretation / alternative explanation / evidence still missing

Function / feel / loop / slice / return / performance / production cost
For each, record supported, contradicted or untested and link the evidence
Decision / reason / next change / retest conditions / rollback point
```

## What the assistant can do

An artificial intelligence (AI) assistant can prepare controlled starts, instrument timing, check saved outcomes & compare anonymised observations. Give it only material approved for that use.

> Group the observations by the decision we’re testing. Keep direct quotes, observed actions & your interpretation separate. Cite participant codes and events. Flag anything prompted, missing or contradicted. Give one competing explanation for each finding & the smallest test that would distinguish them. Do not invent reactions or infer enjoyment from playtime alone.

If only the developer has played, label the result a self-test. An automated run can verify the crane completed a job. It can’t tell you how it felt to land the load.

[Design, game examples & playtest references](REFERENCES.md#player-experience-and-playtesting) · [Production index](README.md)
