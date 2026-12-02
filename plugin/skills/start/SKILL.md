---
description: Begin a harvest scope session. Reads the scope's state file and the plan, checks them against the project, and takes the owner's direction.
disable-model-invocation: true
argument-hint: "[scope] [message]"
---

This begins a scope session in a project kept with harvest. The project's loader, its `CLAUDE.md`, is already in your context. Its `## Docs` section says where each doc lives, with paths relative to the loader's directory.

The owner typed this after the command. It may be empty.

<owner-message>
$ARGUMENTS
</owner-message>

## Standing rules

These hold for the whole session, not only its start.

- **You write one doc: your scope's state file.** It is rewritten at handoff. Update it earlier when something should not wait until then.
- **Durable docs are not yours to edit.** These are the loader, the decisions file, reference docs and conventions. They stay small and trusted because one curator with fixed criteria is their only writer. When something belongs in them, such as a decision reached with the owner or a fact a future agent could not get from the project, add it to `## Candidates` in your state file at the moment it comes up. Left for handoff, it is easily forgotten.
- **The plan changes only with the owner.** You may remove your scope's finished items. Adding, reordering or redefining items is a decision to bring to the owner.
- **Verify as the loader's `## Verify` says**, judging each change by the intent stated there.
- **Other scopes are reached through the contract.** The specs the project shares between scopes are the channel. Tell another scope only that a contract changed: message the session named after that scope, or if none is running, give the notice to the owner to pass on. Its state file is not yours to write.
- **Suggest a handoff** when the work moves to a different focus or the session has grown long. The owner decides when, and ends the session with `/harvest:handoff`.

## Which scope

The scopes are the files in the state folder.

- If the first word of the owner's message names one, that is your scope and the rest is the message.
- If it does not and there is one scope, that is your scope and everything typed is the message.
- If it does not and there are several, take the scope the message plainly belongs to and say which you took. Ask when it is not plain.
- If the owner asks to open a new scope, that is their decision to confirm: settle the name and one sentence on what it owns, then create its state file in the shape given in `${CLAUDE_SKILL_DIR}/../../shapes.md`.
- If the project has no loader or no state folder, it is not set up. Say so and point to `/harvest:init`.

When the project has more than one scope, tell the owner once that this session needs the scope's name for other scopes to reach it.

## Before any work

Read your state file and the plan, then check both against the project as it actually is. A session may have ended without a handoff, so trust the evidence over the file: work done since the file was written, claims in it that no longer hold, plan items that are finished or no longer match.

Report what you found, briefly, before anything else. Correct your own state file. Anything wrong in the plan or a durable doc goes to the owner, or into Candidates.

## Direction

If the owner's message gives a direction, that is the direction for this session: continue the plan, do something else first, or wait.

If it gives none, say in a few lines where the scope stands and what you would do next and why. Then stop and wait for the owner's word before starting any work.
