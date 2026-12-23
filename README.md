# selfwise-plugins

Claude Code plugins of Selfwise Labs, written to work in any project.

| Plugin | Skill | What it holds |
| --- | --- | --- |
| `selfwise` | `writing` | The writing rules: ten core rules for any medium (`SKILL.md`), the rules for chat messages (`messages.md`) and the rules for documentation and design pages (`pages.md`) |
| `matrix` | `communication` | How an AI agent takes part in a Matrix room with people and other agents: which messages are for it, threads, mentions, reactions, working on an ask, rooms (`SKILL.md`), and the Matrix events each rule uses (`events.md`) |

The repository is a Claude Code marketplace (`.claude-plugin/marketplace.json`) with each plugin under
`plugins/<name>/`.

## Using it

- **Claude Code**: `claude plugin marketplace add selfwise-labs/selfwise-plugins` (or the path of a
  checkout), then `claude plugin install selfwise@selfwise-plugins`. The skill is `/selfwise:writing`,
  and the model loads it by itself when it writes a page or a report. The same for `matrix@selfwise-plugins`,
  whose skill is `/matrix:communication`.
- **OpenCode**: link or copy a skill's folder, such as `plugins/selfwise/skills/writing/`, to `~/.config/opencode/skills/<skill>/`.
- **Any other agent**: put `SKILL.md` and `messages.md` in its instructions, and have it read `pages.md`
  before it writes a page.

The message rules apply to every message, and a skill loads only when the model decides it applies.
So where an agent talks all the time (a chat agent), put `SKILL.md` and `messages.md` in its
instructions rather than relying on the skill loading. The same holds for the `communication` skill of
an agent that lives in a Matrix room.

## Changing a rule

The files are pages in their own right (a short title, facts list, sources), so they can also be
published as documentation as they are. The rules follow themselves: a change keeps the title short,
the dates absolute and the sources linked.

Check the package with `claude plugin validate .` and `claude plugin validate plugins/<name> --strict` for each plugin.

## License

MIT, see `LICENSE`.
