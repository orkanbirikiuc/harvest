---
description: End a harvest scope session. Runs the before-handoff check, rewrites the scope's state file, trims the plan, saves the work, and reports waiting candidates. Can also close a scope.
disable-model-invocation: true
argument-hint: "[message]"
---

This ends a scope session. After it, a fresh session picks the scope up from its state file alone, so whatever that session needs must be in the file. Do not write a prompt for it.

The loader's `## Docs` section says where each doc lives, with paths relative to the loader's directory. The shape of the state file is in `${CLAUDE_SKILL_DIR}/../../shapes.md`.

The owner typed this after the command. It may be empty.

<owner-message>
$ARGUMENTS
</owner-message>

If this session has no scope, ask which scope is being handed off before doing anything.

## Handing off

1. **Run the before-handoff check** from the loader's `## Verify`, in the background while you do the rest. Record whether it passed. If it fails, this is not the moment to start fixing: put the failure under Open problems with the evidence, and the next session starts from there.

2. **Rewrite the state file.** Read it from disk first, because the curator or the owner may have changed it since this session read it. Then write the present truth under the fixed headings.
   - Leftovers stay until they are closed. Carry forward every one still open and add what this session deferred.
   - Candidates stay until the curator clears them. Carry forward the ones still in the file on disk and add this session's. Do not bring back one that was cleared.
   - Open problems carry evidence and what was ruled out, with any suspicion labelled unverified.
   - The file describes where things stand. What the session did belongs with the work's own history, not here.

3. **Trim the plan.** Remove this scope's finished items. Change nothing else in it. If the current milestone has no items left, tell the owner.

4. **Save.** Record the session's work and the docs the way this project saves work: the loader's `## Working here` says how when it is not obvious. Save only what belongs to this scope, since other sessions may share the same files. Publish nothing further than the project's practice already does.

5. **Report**, in a few lines: the check's result, what was saved, and how many candidates wait across all state files, so the owner can decide whether to run `/harvest:curate`. The next session begins with `/harvest:start`.

## Closing a scope

If the owner's message asks to close or retire this scope, that is their decision to confirm, along with which scope receives what is left. Then do steps 1 and 3 above, and instead of rewriting the state file:

- Move its open problems, leftovers and candidates into the receiving scope's state file. This is the one time a scope writes another scope's file.
- List for the owner any plan items still assigned to the closed scope. Reassigning them is the owner's decision.
- Delete the state file, save, and report.
