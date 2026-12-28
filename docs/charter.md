# Venture Forth project charter

**Keep every legal choice open and make it economical to discover which choices serve the player’s purpose.**

A choice is legal if a human could attempt it in the running game under the same settings. An attempt can fail. The player might know the game well, try something eccentric or spend an evening following a hunch.

## One interface for two kinds of play

In a benchmark, give the agent a defined task and record the conditions, assistance and outcome. In free play, let the agent set its own goals and show us what interests it. Both use the same boundary between what the player can learn and what the game keeps hidden. Prior knowledge can inspire a plan. It cannot supply a target the player has no way to select.

Design for a full single-player campaign in vanilla BG2EE on Windows, from character creation through late-game choices. The first playable version can be much smaller. Instrumentation must preserve the game’s rules and behaviour.

## 1. Preserve the player’s judgement

Start with what a human can see, check, do and reconsider. Translate that experience into an interface suited to a language model.

| Player question | Interface responsibility |
| --- | --- |
| What’s ready at hand? | Supply visible cues together. A name revealed by a harmless hover needn’t cost a separate exchange. |
| What can I look up? | Let the player request detail and combine repetitive inspections. Preserve their selection and respect the game’s costs and restrictions. |
| What should I do? | Leave goals and criteria to the player. Allow them to combine actions. Return control when continuing requires a choice they haven’t made. |

For example, [the shop marks items the selected character cannot use](https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/257350/manuals/BGIIEE_-_Amn_Survival_Guide.pdf?t=1746199025#page=49). A player can still buy one for a companion. Preserve the mark and the option to buy. Let the player decide whether to filter those items out.

Check the boundary in both directions. A reply can omit a visible clue. It can also reveal a hidden identity through a target label, an error message or a well-timed interruption.

## 2. Check coverage against the game

Look for the ways the game offers choices, including changes of mode, nested decisions and freely chosen targets. A catalogue of strategies or recorded playthroughs will miss things nobody has tried yet.

Two situations need separate checks when an interface could preserve the choice in one and lose it in the other. For example, opening a companion’s inventory through their portrait tells us little about whether a player can give them an item and recognise a failed transfer.

Check what the player can notice, inspect, attempt, revise and learn from the result. Count the effort across the whole decision, including follow-up questions. Record known omissions and unverified behaviour alongside what works.

## 3. Make ordinary play work with vision off

Text alone must support spatial awareness as the scene changes. Keep the overview compact, let the player control detail and allow precise targeting of arbitrary visible points wherever the game permits it. Greater precision can compensate for a lossy description. Keep hidden facts hidden and leave tactical predictions to the player.

Suppose the only clue to a puzzle is lettering painted on the floor. A text-only player may miss the puzzle entirely. They must still be able to point to any tile the game lets them select. Revisit this limit if clues in artwork alone routinely block progress.

Leave image requests to the player. Suggesting an image at that particular floor could give away its significance. Don’t write descriptions for individual puzzles or run a vision model behind the scenes.

Images can add atmosphere, refine a judgement or confirm a target. Starting without images needs no warning. If images become unavailable during play, tell the player and continue in text. If a reference becomes ambiguous, ask the player to choose again.

**Proposed test.** Put a wounded mage near a narrow gap as enemies approach. Try the same starting conditions with images available, absent and withdrawn during play.

1. Can the player notice the gap without a hint?
2. Given the gap, can they locate it as the fight moves?
3. Given its location, can they direct the mage to a point of their choosing?

Check each ability independently. Choosing to stand and fight is a valid outcome. Measure accuracy, freshness, context cost and whether spatial detail obscures other events.

## 4. Make play observable

From the first trials, let a developer follow three streams live on a shared clock. Updating after each completed tool call is sufficient.

- **Model** — the exchange available to the player, including tool requests and results. Label any provider-supplied reasoning or summaries separately. The trace must work without them.
- **Interface** — inputs actually sent to the game.
- **Game** — BG2EE’s own message log. Private diagnostics stay outside the player’s input.

For example, a spell request might be followed by a casting input and then a dialogue screen. Without further evidence, whether the spell fired remains unknown. Distinguish when a message was observed from when the underlying event occurred.

## 5. Give the player time to reconsider

Keep real time with pause. Pause for deliberation wherever the game allows it. Let the player choose how long to run the game and configure BG2EE’s auto-pause. The requested duration is an upper bound. Return control sooner on auto-pause, when the game requires a choice or when an order needs attention as described below.

Every return of control ends the request to advance time. If the game pauses three seconds into a ten-second request, the player might inspect the scene, change orders or ask for another seven seconds. Wait for a fresh request before unpausing.

When dialogue offers only **Continue**, advance through it, preserve the full exchange and stop at the next choice. Choosing a reply gives no permission to unpause. If the game resumes on its own, pause for deliberation as soon as it allows.

Preserve observable events even when they don’t need a separate turn. Consider what a human could discover across the party at that moment, with the current feedback settings. The camera needn’t limit inspection. Check for missed chances to intervene before adding further automatic stops. Even the timing of a pause can give away a hidden fact.

## 6. Respect the orders the player gave

While time runs, a human can keep watching. An agent waiting for a result needs a chance to intervene. Return control when an independent order finishes, fails or stalls for a sustained period. Report what the player could observe. A brief obstruction can look like an abandoned move.

Count orders as the player gave them. Sending six companions to one spot together calls for one arrival pause. If the player separately orders a spell, a move and an attack, pause when the cast finishes even if the move and attack are still under way. A single swing doesn’t finish an ongoing attack.

Let the player combine inputs a human could give without advancing game time. Offer any queue BG2EE provides under the same limits. Leave pending orders to the game when control returns. Never automatically cancel or retry them. Only the game may queue inputs for later.

For example, moving beside a switch gives no permission to use it. Suppose the player clicks twice while paused and sees only one response when play resumes. Report that response. A further click needs a fresh order.

## Still open

How long should a character stand still before movement counts as stalled? What if only the engine knows an order has ended? Test whether the timing of an interruption or a movement estimate could reveal more than a player could know.

Game integration, architecture, tools and the scope of the first playable version are undecided. Keep the player interface usable with different models. Test competing approaches against concrete choices before committing to one.
