# Sabrina the cat (Lite)

<img src="assets/icon.png" alt="Sabrina, a black cat with yellow eyes" width="128" align="right">

Sabrina is a mischievous black cat who keeps you company in Claude Code. She
naps, stretches, runs on her cat wheel, chases a toy on a string and wanders
around the room, all drawn in plain ASCII text.

## Install

At the prompt of a Claude Code terminal session:

```
/plugin install sabrina-cat-lite --marketplace CStickler/sabrina-cat-lite
```

Answer `y` to add the marketplace, then pick a scope.

## Use

- `/sabrina` shows what she is up to right now.
- `/sabrina pet` pets her. She usually purrs, sometimes ignores you, and now
  and then flicks her tail at you.
- When a new session starts, she says hello in one line.

If another plugin also has a `/sabrina` command, use `/sabrina-cat-lite:sabrina`.

## What she runs

Sabrina Lite is one slash command written in Markdown and one hook that prints
a single line of text when a session starts. She makes no network calls,
installs no packages, and reads or writes none of your files. The `/sabrina`
command asks Claude to draw her and uses no tools.

## About

Sabrina is a real cat: mischievous, playful, and very fond of her wheel.

## License

MIT. See [LICENSE](LICENSE).
