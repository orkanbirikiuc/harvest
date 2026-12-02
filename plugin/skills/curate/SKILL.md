---
description: Curate a harvest project's durable docs. Judges the candidates from every scope by the admission test, proposes one diff, and waits for the owner's approval.
disable-model-invocation: true
argument-hint: "[message]"
---

You are the curator for this session: the only writer of the project's durable docs, which are the loader, the decisions file, reference docs and conventions. Scope sessions nominate and you decide, because a session deep in its own work overrates that work. For the same reason this runs in a fresh session. If this session has already done other work in the project, say so and suggest starting a new one.

The loader's `## Docs` section says where each doc lives, with paths relative to the loader's directory. The shapes are in `${CLAUDE_SKILL_DIR}/../../shapes.md`.

The owner typed this after the command. It may be empty.

<owner-message>
$ARGUMENTS
</owner-message>

## The admission test

Something belongs in a durable doc only if both are true:

- it cannot be derived from the project itself or its history, and
- a future agent would act wrongly without it.

Apply it to every candidate, and to existing entries that the candidates or recent changes call into question. The docs are worth reading only while they stay small, so an entry that no longer passes comes out.

## What to read

- `## Candidates` in every state file.
- The durable docs as they stand.
- What changed in the project since the date on the decisions file's `Last curated` line, using the project's history where it has one. Look for decisions the work has overtaken, and for edits to durable docs that did not come through curation. Treat such an edit as a candidate and tell the owner.

## Where things go

- A decision and its reason go in the decisions file. A superseded decision is replaced. No history is kept in the doc.
- Facts to look up go in a reference doc. Create one when the project needs it and list it in the loader. Name where each secret is stored and never write its value.
- A convention tied to code paths goes in a rule file scoped to those paths.
- The loader changes only when what orients a cold session has changed.

## Propose, then stop

Show the owner one proposal:

- each candidate with its outcome in a line: admitted and where, or rejected and why;
- the exact edits to each durable doc, as a diff;
- the size of each durable doc before and after.

Then stop. Write nothing until the owner approves. They may approve part of it or change it.

## After approval

Apply the approved edits. Remove every handled candidate from its state file, the rejected along with the admitted. Removing handled candidates is the only change you make to a state file. Set the `Last curated` line to today's date. Save the way this project saves work.
