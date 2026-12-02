# Platform facts

Claude Code behavior that harvest relies on. Each fact says how it was checked: **ran** means observed on Claude Code 2.1.333 with Fable 5.2 on 2 December 2026, **docs** means read in the documentation on that date and not run. Re-check a docs-only fact before building on it.

## Plugin and install

- A marketplace file at the repo root with `"source": "./plugin"` validates, and `--plugin-dir ./plugin` loads the plugin for one session. (ran)
- A marketplace added from a local path loads the plugin in place. Edits are live at the next session start or `/reload-plugins`, and the version string is ignored. (ran: `claude plugin list` shows it read from this repo's `plugin/`)
- A marketplace added from GitHub copies the plugin into a cache. With `version` set in `plugin.json`, nothing updates until that string changes, and third-party marketplaces do not auto-update by default. (docs)
- `CLAUDE.md` at a plugin root is not loaded, and the validator warns about one. This is why the plugin sits in `plugin/`. (docs)
- Local plugins do not load in cloud sessions, which take plugins from the claude.ai account. (docs)

## Output style

- A plugin output style with `force-for-plugin: true` applies whenever the plugin is enabled and overrides the user's `outputStyle` setting. (ran)
- It also applies in a session started with `--agent`, together with the agent's own prompt. (ran)
- It applies to the main conversation and forks, not to other subagents. (docs)
- `keep-coding-instructions` has no effect on current models. They get a shorter system prompt that has no such section. It matters only on older models or with `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT=0`, so it stays set. (docs)

## Skills

- Text typed after a skill command arrives intact in `$ARGUMENTS`, including several lines and quotes. With nothing typed it is empty, while `$0` stays as literal text, so the skills use only `$ARGUMENTS`. (ran, headless)
- `${CLAUDE_SKILL_DIR}` is replaced in a plugin skill's body, and a skill can read a file elsewhere in the plugin through it. (ran)
- `disable-model-invocation: true` keeps a skill's description out of context until the owner invokes it. (docs)
- A skill's content stays in the conversation for the session. With compaction off it is never trimmed. (docs)
- In headless mode a skill runs when the prompt starts with its command, and `-c` continues the last session in that directory. (ran)

## Agents

- An enabled plugin's agent can be delegated to by any session, and its description sits in every session's context. (docs)
- Plugin agents ignore `permissionMode`, `hooks`, `mcpServers` and `initialPrompt`. (docs)

## Project docs

- `CLAUDE.md` loads from the working directory and every directory above it, so a loader in a directory above several repositories reaches sessions started inside any of them. (docs)
- `CLAUDE.md` does not load from a session scratchpad. Fixtures need a real directory. (ran)
- Rules in `.claude/rules/` with a `paths` field load when a matching file is read. (docs)

## Sessions

- Messages between two sessions in `auto` mode are delivered without approval. A message cannot approve a permission prompt or change configuration. (docs)
- A session answers to the name given with `--name` or `/rename`. (docs)
- Auto memory, auto-compaction and idle compaction are off in the owner's `~/.claude/settings.json`. (ran)

## Not yet run

- A long pasted message after a skill command in an interactive session.
- A real message between two live scope sessions.
- Whether the standing rules from `start` still hold late in a long session.
- A scope session started inside a repository, writing docs in the directory above it. The write is outside the session's working directory, so it may ask for permission.
- `claude plugin eval` on these skills. Every run is a real model call, and skills that stop at a gate need multi-turn cases.
