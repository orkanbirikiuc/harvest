---
description: Set a project up with harvest. Assesses the owner's brief, agrees a first milestone, and writes the loader, decisions file, plan and first state file.
disable-model-invocation: true
argument-hint: "[brief, or where to find it]"
---

This sets a project up with harvest: a small set of docs that serve as the project's memory, each with one job and one writer. Their shapes are in `${CLAUDE_SKILL_DIR}/../../shapes.md`. Read it before writing anything.

The owner typed this after the command. It may hold the brief, say where the brief is, or be empty.

<owner-message>
$ARGUMENTS
</owner-message>

The brief is the owner's account of what they want to build, in whatever form it arrives. If you cannot find one, ask.

## Assess before writing

Give the owner your honest assessment of the brief: where you disagree, what is unclear or missing, what you would do differently, and what carries the most risk. Ask for what you need. The brief is where a conversation arrived, not a specification, and the project is better for being challenged now.

In a project that already has code or docs, read what exists first. Derive what you can from it and ask only for what it cannot tell you. Existing docs, including an existing `CLAUDE.md`, are source material to judge by the admission test below. Do not overwrite or remove one without showing the owner what would be lost.

Propose the first milestone from your own assessment, with an outcome that can be observed, and agree it with the owner.

Stop here until the owner has answered. Whether the brief stands after your pushback is their decision, and nothing is written before it.

## Settle with the owner

- **Where the docs live.** The project root is where the loader goes: the repository, or the directory above the repositories when the project spans several. Use the default paths in the shapes file unless the owner wants others.
- **Verification.** Start from a light default and fit it to the project's stack: a quick check that takes seconds for everyday changes, and a fuller one before handoff that returns pass or fail. The aim is a solid core without keeping the owner waiting. If the project has nothing to check yet, write what the checks will be once it does.
- **How work is saved**, when that is not obvious from the project. If the docs will not be under any version control, tell the owner that overwritten docs then leave no history.

## Write the docs

- **Loader.** Only what a cold session needs and could not work out.
- **Decisions file.** The brief's direction becomes `Intent and constraints`. Each decision carries its reason and what was rejected, so a later agent can judge it and push back.
- **Plan.** The agreed milestone in detail, later ones in a line each.
- **State file.** One scope to start, named `main` unless the owner prefers another name.
- **Reference doc.** Only if the brief holds facts of that kind. No secret values, only where each is stored.
- The harvest version for the loader's last line is in `${CLAUDE_SKILL_DIR}/../../.claude-plugin/plugin.json`.

Everything in these docs must pass the admission test: it cannot be derived from the project or its history, and a future agent would act wrongly without it. Give the reasons and leave out the how. Do not transcribe the brief. Docs that start crowded stay crowded.

## Stop for review

Show the owner what you wrote and the size of each doc, then stop. Whether the initial docs are right is their decision. When they approve, save the docs the way this project saves work. The brief is now consumed, so ask whether to remove it.

Work begins in a new session with `/harvest:start`.
