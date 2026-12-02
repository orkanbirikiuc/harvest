# harvest

The owner's agentic development workflow: one Claude Code plugin, plus a small set of docs inside each project that uses it. It serves a solo developer who runs several unrelated projects with Claude Code agents and stays closely involved in each.

## Docs
- Decisions: docs/decisions.md
- Plan: docs/plan.md
- State: docs/state/
- Reference: docs/platform.md (Claude Code behavior harvest relies on, and how each fact was checked; read before relying on a platform feature)

These docs are kept with harvest. A session begun with /harvest:start works on a scope. Any other session reads them and leaves them unchanged.

## Verify
- Default: `claude plugin validate . && claude plugin validate ./plugin`. Enough for wording changes.
- Before handoff: the same, plus a fixture run of each skill whose behavior changed.
- Intent: keep the core solid without keeping me waiting. Judge each change by that.

## Working here
- The product is `plugin/`. Everything else is this repo's own docs.
- The owner's machine loads the plugin from this working tree, so an edit under `plugin/` is live in every project at its next session start. Leave it working after each change.
- Fixture runs: copy `~/projects/harvest-sandbox/fixture` and run `claude -p --plugin-dir <this repo>/plugin "/harvest:<skill> ..."` inside the copy. Continue a run with `-c`.
- A released change bumps `version` in `plugin/.claude-plugin/plugin.json` and adds a `CHANGELOG.md` entry.
- Work is saved as commits on `main`. Pushing is the owner's call.

Set up with harvest 0.1.0.
