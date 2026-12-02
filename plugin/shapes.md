# harvest file shapes

The headings and labels below are fixed, so every project reads the same way and a doc can be found by its label. The content under them is free.

Paths are whatever the project's loader declares. The ones shown are the defaults, relative to the directory that holds the loader. That directory is the project root: the repository, or the directory above the repositories when a project spans several.

## Loader

`CLAUDE.md` at the project root. It is the one file that loads by itself, so it holds only what orients a session that starts cold and could not be worked out from the project.

```text
# {project name}

{Two or three lines: what this is and who it is for.}

## Docs
- Decisions: docs/decisions.md
- Plan: docs/plan.md
- State: docs/state/
- Conventions: .claude/rules/
- Reference: docs/infrastructure.md (hosts and network; read before touching servers)

These docs are kept with harvest. A session begun with /harvest:start works on a scope. Any other session reads them and leaves them unchanged.

## Verify
- Default: {quick check}. Enough for small and visual changes.
- Before handoff: {fuller check}, run in the background.
- Intent: keep the core solid without keeping me waiting. Judge each change by that.

## Working here
{Only what an agent could not guess: commands, where things sit, how work is saved.}

Set up with harvest {version}.
```

One `Reference` line per reference doc, each with a few words on what it holds and when to read it. The `Reference` and `Conventions` lines appear only once such a doc exists.

## Plan

```text
# Plan

## Current milestone: {name}
Goal: {one or two lines}
Done when: {an outcome you can observe}
- {item} ({scope})

## Later
- {a later milestone in one line}
```

One line per item. Only the current milestone is detailed.

## State file

One per scope, in the state folder, named after the scope. The file is the scope: creating it opens the scope and deleting it closes it.

```text
# {scope name}

Owns: {one sentence}

## Now
## Next
## Open problems
## Leftovers
## Candidates
```

- Now: where the work stands.
- Next: this scope's immediate steps toward its plan items.
- Open problems: evidence and what was ruled out. Any suspicion is labelled unverified.
- Leftovers: deferred items, carried forward until closed.
- Candidates: proposals for the durable docs, carried forward until the curator clears them.

The file describes the present. It is overwritten, never appended to, and it is not a log of what a session did.

## Decisions file

```text
# Decisions

## Intent and constraints
{What the product is for and the limits it must respect.}

## Decisions
### {Decision in one line}
Why: {the reason}
Rejected: {alternatives, and why not}

Last curated: {date}
```

Current decisions only. A superseded decision is replaced, not kept beside its successor.

## Reference doc

Free-form. It holds facts an agent must look up and cannot read from the project, such as hosts, addresses and network layout. The decisions file says why in a line or two and points to it.

A reference doc names where each secret is stored and never contains the value. No secret value goes into any doc.

## Conventions

Rule files where Claude Code loads them, each tied to the code paths it applies to, so a convention follows the code however scopes are regrouped.
