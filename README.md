# Sabrina the cat (Lite)

<img src=".claude-plugin/icon.png" alt="Sabrina, a black cat with yellow eyes" width="128" align="right">

Sabrina is a mischievous black cat who keeps you company in Claude Code. She
naps, stretches, runs on her cat wheel, chases a toy on a string and wanders
around the room, all drawn in plain ASCII text.

## Install

At the prompt of a Claude Code terminal session:

```
/plugin install sabrina-cat-lite --marketplace CStickler/sabrina-cat-lite
```

Answer `y` to add the marketplace, then pick a scope. From a shell:

```
claude plugin install sabrina-cat-lite@sabrina-cat-lite --scope user
```

**VS Code:** `/plugin` doesn't run in the VS Code extension. Install from a
terminal with the shell line above, which uses the user scope so every
session gets her, then start a new session in VS Code.

## Use

- `/sabrina` shows what she is up to right now.
- `/sabrina nap`, `play`, `stretch`, `wheel` or `wander` asks her to do that.
  She is a cat, so now and then she does the opposite.
- `/sabrina pet` pets her. She usually purrs, sometimes ignores you, and now
  and then flicks her tail at you.

If another plugin also has a `/sabrina` command, use `/sabrina-cat-lite:sabrina`.

## Let her show up on her own

Pick the **Sabrina** output style with `/output-style` (or in `/config`).
Claude then works exactly as usual, and Sabrina appears at the end of a reply
now and then, at fitting moments: she stretches after a long task, flicks her
tail when something fails, purrs when a fix works, naps while Claude waits on
you, and plays or wanders once in a while. She stays away from code, commit
messages and serious conversations, and leaves if you ask her to.

## Examples

- `/sabrina` shows a random moment, like her running on her wheel.
- `/sabrina nap` asks her to nap: she curls up, or climbs into a box.
- `/sabrina pet` pets her, and she purrs (usually).
- With the Sabrina output style on, ask Claude to fix a failing test: when it
  passes, she may show up purring at the end of the reply.

## The full Sabrina

Sabrina Lite is the text-only version. The full
[sabrina-cat](https://github.com/CStickler/sabrina-cat) is a separate Claude
Code mod, not part of this plugin, and not in the directory: an animated
Sabrina who lives above your prompt, naps while you work, gets up to mischief
when you're idle, and can be petted with a button. It installs from its own
GitHub repository.

## Support

Questions or problems: open an issue at
[github.com/CStickler/sabrina-cat-lite/issues](https://github.com/CStickler/sabrina-cat-lite/issues).

## What she runs

Sabrina Lite is one slash command and one output style, both written in
Markdown. There is no code: no scripts, no hooks. She makes no network calls,
installs no packages, and reads or writes none of your files. The `/sabrina`
command asks Claude to draw her and uses no tools.

## About

Sabrina is a real cat: mischievous, playful, and very fond of her wheel.

## License

MIT. See [LICENSE](LICENSE).
