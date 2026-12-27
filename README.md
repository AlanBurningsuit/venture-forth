# Venture Forth

An open-source project to let AI agents play *Baldur’s Gate II: Enhanced Edition* through an interface designed for language models.

Imagine a wounded mage in a crowded doorway. Can the agent spot a gap, judge whether there’s time to get through it and point to the exact patch of floor it wants? Can it decide to stay and fight instead?

Venture Forth aims to give the agent the same opportunities a human player has to notice, investigate, act and change course. We want to measure how well agents play difficult encounters and watch what they choose to do when given the freedom to explore.

**Status — design stage.** There’s no playable build yet. Our reference is single-player BG2EE on Windows with vanilla gameplay. The [project charter](docs/charter.md) sets out the decisions so far, examples to test them against and the questions still open.

## Contributing

You can help at this stage without installing the game. Read the charter and look for a situation where following one of its principles could cost the player a choice.

[Open an issue](https://github.com/AlanBurningsuit/venture-forth/issues) describing what the player can do, what the interface might miss and how someone could check. For a game observation, include the relevant settings and a source or steps to reproduce it. Label thought experiments as such.

For a change, use a short-lived branch and open a focused pull request against `main`. Explain what changed and how you checked it. Discuss changes to the charter in an issue first.

## Licence

[MIT](LICENSE). Venture Forth is an unofficial project. Game files and assets are excluded.
