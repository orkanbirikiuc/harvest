# Decisions

## Intent and constraints

harvest replaces a workflow that grew by small changes and was never reviewed as a whole. The failures it answers, as the owner reported them:

1. Docs crowded over time, because each agent recorded its own session as a large part of the project.
2. Docs were maintained by the agent with the fullest context and the narrowest view.
3. Leftovers piled up behind big tasks and hurt later.
4. The owner was not in the loop on the docs, did not trust them, and re-typed the way of working into most prompts.
5. Everything depended on the owner's wording: handoff procedures, roles and messaging lived in project docs and prompts.
6. The owner carried messages between agents by copy and paste.
7. Agents ran 20 to 30 minutes of tests for small changes.
8. Per-milestone plan files went stale when plans changed.

Principles:

- **Basic over complete.** A few invariants and one primitive. Never prepare for cases.
- **Constrain artifacts and gates, never method.** harvest fixes where things are written and when control passes to the owner. It says nothing about how an agent thinks, which tools it uses, or how a project is versioned.
- **A project's own choices go in its loader.** Where the workflow would otherwise have to assume something about a project (how work is saved, how it is verified, where repositories sit), the loader states it for that project.
- **Split docs by lifetime and owner.** Crowding came from one doc base doing several jobs, written by every agent.
- **Give the why, withhold the how.** A fresh agent needs reasons to own the work and push back, not a prescribed solution.
- **Workflow procedures live only in the plugin.** A project's docs hold project content.

The kernel:

1. The owner's way of working sits at system-prompt level, outside every project.
2. Each project has one loader: what it is, where each doc lives, how to verify.
3. Each scope has one state file, overwritten at handoff.
4. The plan is one file. Agents may remove finished items; only a decision with the owner adds or reorders.
5. Durable docs (loader, decisions file, reference docs, conventions) change only through the curator, on the admission test.
6. Handoff is one procedure, the same for every scope.
7. Every human action is a named gate.

The admission test: something enters a durable doc only if it cannot be derived from the project or its history, and a future agent would act wrongly without it.

The change rule: after the first version, the kernel changes only after a failure observed in a real project. Anything case-specific becomes an optional skill beside the kernel, never a branch inside it.

Future direction, not to be built now: agents on the owner's servers and a supervisor that handles the mechanics (launching sessions, routing, triggering handoffs, approving routine doc diffs) while direction stays with the owner. harvest must not block it. Four properties keep the door open: every human action is a named gate; state lives in files with fixed labels; verification returns pass or fail; procedures are skills, not habits. A supervisor would drive sessions headlessly, because a cross-session message cannot approve a permission prompt.

## Decisions

### One plugin holds the whole workflow
Why: one versioned unit installed once per machine; a change reaches every project at once; nothing is copied into projects.
Rejected: loose user-level files (no version, no single unit); per-project copies (drift).

### The plugin installs from this working tree for now
Why: during the trial, fixes must reach the owner's real projects without a release step. A local-path marketplace loads the plugin in place.
Rejected for now: the GitHub source, which only updates when the version string changes. Move to it when the kernel settles or a second machine appears. The version and changelog are kept regardless, as the record that loaders point to.

### The way of working is an output style forced by the plugin
Why: it is behavioral, stable and the owner's, and it was being re-typed. `CLAUDE.md` content reaches the model as a user message, which is the weaker place. Few lines, since each extra one weakens the rest. Forcing it means no per-machine setting to forget.
Rejected: a user-level `CLAUDE.md`.

### Verification is not part of the way of working
Why (owner): beside the way of working it would either dilute it or get more weight than wanted.

### Verification is light, judged by intent, and set per project
Why: the owner's projects do not carry big-company risk, a solid core matters, and waiting is the real cost (failure 7). A quick check for everyday changes, a fuller one in the background before handoff, no time limits. It lives only in the loader.

### `CLAUDE.md` is a small loader, not a knowledge base
Why: it is the one file that loads by itself, so any cold session can orient without a handoff prompt. Large, derivable context files cost more than they return, so it holds only what cannot be derived.

### A scope is its state file
Why: scopes become cheap and disposable. A milestone scope, a split, a merge, a monorepo and a multi-repo project are all opens and closes, with no registry to keep in sync. Conventions attach to code paths, so they survive any regrouping.
Rejected: a procedure per case; fixed roles.

### One scope by default
Why: each added scope adds a coordination surface. Split when context pressure or parallel work demands it.

### State files are overwritten, not appended
Why: an overwritten file cannot accumulate. What a session did belongs with the work's own history.

### Handoff re-reads the state file from disk before rewriting it
Why: the curator normally runs after a handoff, but with several scopes another scope's session can be live while it clears candidates. A session rewriting from its own memory would bring cleared candidates back.

### Candidates are written down when they arise, not at handoff
Why: with one curator, the failure mode moves from crowding to under-nomination. A tired agent at handoff forgets the decision made two hours earlier.

### Durable docs change only through the curator
Why: failures 1 and 2. One judge with fixed criteria replaces many tired ones, and the owner gets one small diff to approve.

### The curator is a skill run in a fresh session, called by the owner
Why: the owner talks to it directly, and a long-lived curator would build the session bias it exists to remove. As a skill it launches like the other procedures and stays out of every other session's context.
Rejected: an agent definition. Any session could delegate to it and bypass the owner's diff gate, `--agent` replaces the whole system prompt, and a plugin agent cannot restrict its own writes.

### The last curation is a date line in the decisions file
Why: it works whether a project has one repository, several, or no version control for its docs.
Rejected: a git tag or a commit convention, which assume one repository and one tool.

### All four skills are owner-invoked only
Why: each is a gate or ends at one. It also keeps their descriptions out of every session's context.

### A session that did not run `start` has no scope
Why: it needs no reminder mechanism. The loader says such a session leaves the docs unchanged, and the owning scope finds its work at the next start, when state is checked against the project.

### The scope name needs no syntax
Why: the owner's messages are thinking aloud. The first word is a scope only if a state file has that name; otherwise the message is read for which scope it belongs to.

### The decisions file holds current decisions only
Rejected: an append-only log, which crowds. History stays with the project's own history.

### The plan is its own file and stays brief
Why: a decision stays true until replaced, while a plan item is true only until done; mixing them would churn the decisions file. A line per item keeps change cheap (failure 8). The agent proposes the plan from its own assessment.

### Reference docs hold facts; decisions hold reasons
Why: long inventories would bloat the decisions file, and they are read on demand, so their size costs no context.

### Doc paths are per project, under fixed labels
Why (owner): adaptivity. Fixed labels keep docs findable by the skills and by a future supervisor.

### No size caps
Why (owner): add them only if growth hurts. The curator reports sizes so growth is visible.

### The brief is free-form and consumed at init
Why (owner): no template. Its direction survives as the first section of the decisions file and as the plan.

### The owner's message at session start is the direction
Why: sometimes the owner continues the plan, sometimes wants something else first, sometimes wants the agent to wait. Always waiting or always starting fits none of these.

### Between scopes: the contract first, a message only for a contract change
Why: it replaces the owner as message bus (failure 6) without building a chat between agents. When the other scope has no live session, the notice goes through the owner.
Rejected: agent teams, which are lead-and-worker shaped; letting scopes write each other's state files, which breaks one writer per file.

### Auto memory off, compaction off
Why: the docs are the memory, visible and curated; handoffs replace compaction.

### Left out until a failure asks for them
Hooks (first candidate: a guard on durable docs), size caps, a brief template, code review at checkpoints, a workflow-feedback question at handoff, vector search, persona files, a dictation-structuring agent, a supervisor.

Last curated: 2026-12-02
