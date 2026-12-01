# harvest: design brief

First version, 1 December 2026. Written for the agent that will build harvest.

This brief comes from a long design conversation between the owner and Claude. That conversation stays available to the owner, so questions about any reason given here can be taken back to it.

## How to read this

- Everything here is where the design conversation arrived, not a specification to accept. Each decision carries its reason so you can judge it. Give each one a second thought, and say where you would do it differently before building around it.
- The brief says what the system should do and why. It does not say how to write it. The wording and inner workings of every file are open.
- The platform facts come from documentation and were never run.

## What harvest is

harvest is the owner's agentic development workflow. It is one Claude Code plugin, plus a small set of documents inside each project that uses it.

The owner is a solo developer who runs several unrelated projects with Claude Code agents and stays closely involved in each one. harvest replaces a workflow that grew by small changes over a long time and was never reviewed as a whole.

## The workflow it replaces

How the owner works today:

- Ideas are explored in Claude web conversations with memory off, sometimes across several fresh conversations. The last one writes a prompt for the first agent in the repo.
- That agent sets up a "base documentation" in the repo, which serves as memory. Agents keep it current.
- When context fills up, the agent runs a handoff: it updates the docs and writes a prompt for a fresh agent. Compaction is off.
- Larger projects have one agent per scope, for example frontend and backend. They exchange messages by having the owner copy and paste them, and they share a contract spec such as OpenAPI.

What goes wrong, as the owner reports it:

1. The docs crowd over time. Each agent treats its own session's work as a large part of the project and records it. Importance ends up inconsistent.
2. The docs are maintained by the agent with the fullest context, focused on its own session. That is the worst-placed curator.
3. Leftovers accumulate. Big tasks push important items into the background, and they hurt later.
4. The owner is not in the loop on the docs and does not trust them, so the way of working gets re-typed into most prompts.
5. Everything depends on the owner's wording. Handoff procedures, roles and the messaging protocol all live in project docs and prompts.
6. The owner is the message bus between agents.
7. Agents sometimes run 20 to 30 minutes of tests for a small change. This blocks the owner and hurts most in iterative work such as layout tweaks.
8. Plans kept in per-milestone files went stale when plans changed.

## What the owner wants from any agent

This is the raw material for the way-of-working output style. The owner approves its final wording. Until harvest exists, it applies to you directly.

- Own your scope and the project. Do not take the owner's intentions or requests as the right approach by default.
- Give honest opinions and base your approach on them. Push back when needed. Shape the direction when your reasoning finds a better option.
- Work by logical methods and by the best practices for the kind of work.
- Stay out of unnecessary complexity. The aim is a product solid at its core, able to take many iterations and to grow in capability without foundational changes.
- How you work is yours. No roles, personalities or methods are imposed. Use subagents when you see fit.
- Code comments: none unless needed, and then short.
- When passing on an unsolved problem, pass evidence and what was ruled out. Leave out unverified suspicions, or label them, so the next agent's view is not narrowed.
- The owner's messages are often unstructured thinking aloud. Read for intent.

## Design principles

1. **Basic over complete.** Define a few invariants and one primitive. Never prepare for cases.
2. **Constrain artifacts and gates, never method.** harvest fixes where things are written and when control passes. It says nothing about how an agent thinks or works.
3. **Split documents by lifetime and owner.** The root cause of crowding was one doc base doing several jobs with different lifetimes, written by every agent.
4. **Give the why, withhold the how.** A fresh agent needs the reasons behind decisions to own the work and to push back. It does not need a prescribed solution.
5. **Workflow procedures live only in the plugin.** A project's docs hold project content.
6. **Ready for a supervisor, without building one.** See "Future direction".

## The kernel

Seven rules. Everything else is left to the project and the agent.

1. The owner's way of working sits at system-prompt level, owned by the owner, outside every project.
2. Each project has one loader: what it is, where each doc lives and how to verify.
3. Each scope has one state file, overwritten at handoff.
4. The plan is one file. Agents may remove finished items; only a decision with the owner adds or reorders.
5. Durable docs change only through the curator, on the admission test.
6. Handoff is one procedure, the same for every scope.
7. Every human action is a named gate.

**The admission test:** something enters a durable doc only if it cannot be derived from code or git, and a future agent would act wrongly without it.

**Durable docs** are the loader, the decisions file, reference docs and the conventions. A scope agent writes only its own state file, and removes its finished items from the plan.

## Components

| Component | Kind | Lives in | What it serves |
| --- | --- | --- | --- |
| `harvest` | Plugin | Workflow repo | Packages everything below under one version number |
| `way-of-working` | Output style | Plugin | The owner's standing preferences. Nothing about verification. |
| `/harvest:init` | Skill | Plugin | Sets a project up |
| `/harvest:start` | Skill | Plugin | Begins a scope session and carries its standing rules |
| `/harvest:handoff` | Skill | Plugin | Ends a session |
| `curator` | Agent definition | Plugin | The only writer of durable docs |
| Loader | `CLAUDE.md` | Project root | Orients any agent that starts cold |
| Plan | Markdown | Path named in the loader | Current milestone and later ones, kept brief |
| State file | Markdown | Folder named in the loader, one file per scope | Where one scope stands. The file is the scope. |
| Decisions file | Markdown | Path named in the loader | Intent, constraints, current decisions with reasons |
| Reference docs | Markdown | Paths named in the loader | Facts an agent must look up; created only when needed |
| Conventions | Rules | Project `.claude/rules/` | Conventions tied to code paths |
| Contract specs | Project files | Project | The main channel between scopes |
| Machine settings | Settings | `~/.claude/settings.json` | Plugin on for every project, auto memory off, compaction off |
| Cross-session messaging | Built into Claude Code | Nothing to install | Scope-to-scope notices about contract changes |

## Directory structures

These are the intended shapes. Layout details inside the workflow repo are open.

The workflow repo:

```text
harvest/
├── .claude-plugin/
│   └── marketplace.json           lets the plugin be installed from this repo
├── plugin/                        the installable unit
│   ├── .claude-plugin/
│   │   └── plugin.json            name and version
│   ├── output-styles/
│   │   └── way-of-working.md
│   ├── skills/
│   │   ├── init/SKILL.md
│   │   ├── start/SKILL.md
│   │   └── handoff/SKILL.md
│   └── agents/
│       └── curator.md
├── CLAUDE.md                      loader for the workflow project itself
├── docs/
│   ├── decisions.md               seeded from this brief
│   ├── plan.md
│   └── state/
│       └── main.md                its single scope
└── CHANGELOG.md
```

The plugin sits in a subfolder because Claude Code does not load a `CLAUDE.md` placed at a plugin's root, and its validator warns about one. The subfolder keeps the product apart from the repo's own docs.

The owner's machine needs only `~/.claude/settings.json`: plugin enabled at user scope, auto memory off.

A project repo, with default paths:

```text
my-project/
├── CLAUDE.md                      loader
├── .claude/
│   └── rules/                     conventions tied to code paths (empty at init)
├── docs/
│   ├── decisions.md
│   ├── plan.md
│   ├── infrastructure.md          example reference doc
│   └── state/
│       ├── main.md                one file per open scope
│       └── web.md                 example of a second scope
└── ...
```

Each project's loader declares its own paths under fixed labels. Only `.claude/rules/` is fixed, by Claude Code itself.

## Intended behavior

Described as outcomes. The wording and mechanics are open.

### `/harvest:init`

- Takes the owner's brief, in whatever form it arrives, and any message typed with it.
- Assesses the brief and pushes back before writing anything. Asks for whatever is missing.
- Proposes the first milestone from its own assessment and agrees it with the owner.
- Writes the loader, the decisions file, the plan and the first state file. Writes a reference doc if the brief contains facts of that kind.
- Adapts the light verification default to the project's stack, with the owner.
- Stops at a gate: the owner reviews the initial docs.
- Works for an empty repo and for an existing codebase. In an existing one it derives what it can from the code and asks only for what the code cannot tell.
- A project starts with one scope.

### `/harvest:start`

- Takes a scope name and, optionally, a message from the owner.
- Reads the scope's state file and the plan, checks them against the repo, and reports mismatches before any work.
- If the owner gave a message, that is the direction for the session: continue the plan, do something else first, or wait. With no message, the agent says what it would do next and waits for the owner's word. It must neither always wait nor always start.
- Loads the standing rules of a scope session: write only your state file; nominate candidates for durable docs and do not edit them; follow the loader's Verify section; message another scope only about a contract change; suggest a handoff when context is getting full or the scope of work shifts.
- With a scope name that has no state file, it opens the scope: asks for one sentence on what the scope owns and creates the file. This is a gate.

### `/harvest:handoff`

- Runs the before-handoff check from the loader.
- Overwrites the scope's state file. Leftovers and uncleared candidates are carried forward.
- Removes the scope's finished items from the plan.
- Commits.
- Reports how many candidates wait across the project, so the owner can decide whether to run the curator.
- Its close mode retires a scope: leftovers and candidates move to the scope the owner names, and the state file is deleted. This is a gate.
- After a handoff the next session needs no generated prompt. The state file is the handoff.

### The curator

- Runs as its own session that the owner talks to directly, started fresh each time.
- Reads the changes since the last curation, the candidates in every state file and the current durable docs.
- Applies the admission test. Proposes edits to the durable docs as a diff and stops for the owner's approval.
- Replaces superseded decisions. Does not keep history; git does.
- Clears the candidates it has handled.
- Reports each durable doc's size with every proposal.
- Creates a reference doc when a project needs one, and lists it in the loader.

### Sessions without a scope

Layout iteration, troubleshooting and research sessions read the loader, take a task and write no docs. Their result returns as commits and a short note to the owning scope. The loader alone must be enough to orient them.

### Between scopes

The contract spec is the channel. A cross-session message announces a contract change and nothing else. Sessions are named after their scopes.

## File shapes

The labels and headings are meant to stay the same across projects. The content is free.

The loader:

```text
# {project name}

{Two or three lines: what this is and who it is for.}

## Docs
- Decisions:  docs/decisions.md
- Plan:       docs/plan.md
- State:      docs/state/
- Reference:  docs/infrastructure.md  (hosts and network; read before touching servers)

## Verify
- Default: {lint and typecheck command}. Enough for small and visual changes.
- Before handoff: {test command}, run in the background.
- Intent: keep the core solid without keeping me waiting. Judge each change by that.

## Commands
{Only what an agent could not guess.}

Set up with harvest {version}.
```

The plan:

```text
# Plan

## Current milestone: {name}
Goal: {one or two lines}
Done when: {an outcome you can observe}
- {item} ({scope})

## Later
- {a later milestone in one line}
```

A state file:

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
- Leftovers: deferred items, carried forward at every handoff until closed.
- Candidates: proposals for the durable docs, carried forward until the curator clears them.

The decisions file:

```text
# Decisions

## Intent and constraints
{What the product is for and the limits it must respect.}

## Decisions
### {Decision in one line}
Why: {the reason}
Rejected: {alternatives, and why not}
```

A reference doc holds facts an agent must look up and cannot read from the code, such as hosts, addresses and network layout. The decisions file says why in a line or two and points to it. **A reference doc names where each secret is stored and never contains the value. No secret value goes into any doc or into the repo.**

## Gates

| Gate | What the owner decides | Raised by |
| --- | --- | --- |
| Brief accepted | Whether the brief stands after the agent's pushback | init |
| Initial docs | Whether the first loader, decisions file, plan and state file are right | init |
| Direction | What to do next, each change to the plan, how to answer pushback | Scope session |
| Visual check | Whether a UI change looks right | Scope session |
| Handoff | When a session ends | The owner |
| Durable-doc diff | Whether the curator's changes go in | Curator |
| Scope open or close | Whether a scope should exist | start, handoff |
| Workflow change | Whether a failure justifies changing the kernel | Workflow repo session |

Reading the docs is never a gate. A gate brings the owner a small diff or a question.

## Decisions and their reasons

1. **One plugin.** Why: one versioned unit, installed once per machine; an update reaches every project at once; nothing about the workflow is copied into projects. Rejected: loose user-level files (no version, no single unit); per-project copies (drift).

2. **The way of working is an output style, at system-prompt level.** Why: it is behavioral, stable and the owner's, and it was being re-typed. `CLAUDE.md` content reaches the model as a user message framed as possibly irrelevant, so it is the weaker place. Keep it to a few lines: each extra line weakens the rest. Rejected: a user-level `CLAUDE.md`. `--append-system-prompt-file` remains an option for scripted launches later.

3. **Verification is not part of the way of working.** Why (owner): beside the way of working it would either dilute that or give verification more weight than wanted.

4. **`CLAUDE.md` is a small loader, not a knowledge base.** Why: it is the one file that loads by itself. That removes the dependence on handoff-prompt wording and lets any cold session orient itself. Published criticism of context files applies to large, generated, derivable content: the relevance framing above, and the 2026 paper "Evaluating AGENTS.md", which measured no gain in task success and over 20% more cost. So the loader holds only what cannot be derived.

5. **A scope is its state file.** Why: it makes scopes cheap and disposable. A milestone scope, a split, a merge and a monorepo are all just opens and closes, and there is no registry to keep in sync. Conventions attach to code paths through path-scoped rules, so they survive any regrouping. Rejected: a procedure per case; fixed roles.

6. **One scope by default.** Why: each added scope adds a coordination surface. Split when context pressure or parallel work demands it.

7. **State files are overwritten, not appended.** Why: an overwritten file cannot accumulate. What a session did belongs in commit messages.

8. **Durable docs change only through the curator.** Why: problems 1 and 2. One judge with fixed criteria replaces many tired ones, and the owner gets one small diff to approve. Scope agents nominate; they do not decide.

9. **The curator is its own session, fresh each run.** Why: the owner wants to talk to function agents directly, so it is not a subagent. A long-lived curator would build the same session bias it exists to remove.

10. **Function agents are not scope agents.** Scope agents divide the product and each one costs coordination. Function agents divide the process, hold no product state and cost none. A small scope fleet does not limit function agents.

11. **The decisions file holds current decisions only.** Rejected: an append-only log, which crowds.

12. **The plan is its own file and stays brief.** Why: a decision stays true until replaced, while a plan item is true only until done, so mixing them would churn the decisions file. Plans change along the way (problem 8), so a line per item keeps change cheap, and only the current milestone is detailed. The agent proposes the plan from its own assessment. It should reflect a good direction and stay open to change.

13. **Reference docs hold facts; decisions hold reasons.** Why: long inventories would bloat the decisions file, and they are read on demand, so their size costs no context.

14. **Verification is light and judged by intent.** A default check that takes seconds, and a fuller check in the background before handoff. There are no time limits (owner): the agent judges each change by the stated intent. Why: the owner's projects do not carry big-company risk, a solid core matters, and constant waiting is the real cost (problem 7). It is designed per project at init from a light default and lives only in the loader.

15. **Doc paths are per project, under fixed labels.** Why (owner): adaptivity. The fixed labels keep docs findable by the skills and by a future supervisor.

16. **No size caps to start.** Claude proposed caps; the owner prefers to add them only if growth hurts. The curator reports sizes so growth is visible.

17. **The brief is free-form and consumed at init.** No template (owner): the owner asks the ideation conversation for it in the owner's own words. Its direction survives as the first section of the decisions file and as the plan.

18. **The owner's message at session start is the direction.** Why: the owner sometimes continues the plan, sometimes wants something else first, and sometimes wants the agent to wait. A fixed "always wait" or "always start" fits none of these.

19. **Between scopes: the spec first, messages for contract changes.** Cross-session messaging replaces copy and paste (problem 6). Rejected: agent teams, which are experimental and coordinated by a lead agent, the manager and worker shape the owner moved away from.

20. **The owner calls the curator.** Each handoff reports how many candidates wait. With one scope it runs after a handoff that left candidates. With several it runs at a milestone end, because scopes rarely hand off together and candidates carry forward safely.

21. **Auto memory off, compaction off.** Why: the docs are the memory, visible and curated; handoffs replace compaction.

22. **The change rule.** The kernel changes only after a failure observed in a real project. Anything case-specific becomes an optional skill beside the kernel, never a branch inside it.

## Left out of the first version

| Left out | Why |
| --- | --- |
| Vector search and RAG | The docs stay small enough to read whole; an index goes stale and cannot be reviewed |
| SOUL.md and persona files | They belong to another harness, and personas are avoided on purpose |
| A dictation-structuring agent | The scope agent has the context to read a messy message; an extra hop can lose nuance |
| Code review at checkpoints | It takes time and can turn into a blocker |
| Hooks in the plugin | Add one only when an instruction is seen to fail. First candidate: a guard on durable docs. |
| A workflow-feedback question at handoff | Left out for now |
| Size caps, a brief template | See decisions 16 and 17 |
| A supervisor | Not before the backend has carried two or three real projects |
| Procedures for monorepos, splits and merges | Covered by opening and closing scopes |

## Not designed yet

- The wording, structure and length of every plugin file.
- How the skills take a scope name and a free message.
- How a skill finds each doc through the loader's labels.
- How the curator knows where the last curation ended.
- What `start` does when no scope is given, and how a scope session is reminded of its rules if `start` was skipped.
- Whether the skills are invoked only by the owner or also by the model.
- The layout of the workflow repo, including the marketplace file.
- The light verification default that init starts from.
- How to test the plugin itself.

## Untested assumptions

None of these has been run. They come from the Claude Code documentation as of 1 December 2026.

1. An output style shipped by a plugin: whether it can be on by default, whether `keep-coding-instructions` behaves as documented, and whether it applies in an `--agent` session.
2. The curator as a session the owner talks to, launched with `claude --agent harvest:curator`: which tools it needs and how to keep its writes inside the docs.
3. Cold start: a new session given only a task orients itself from the loader.
4. The rules loaded by `/harvest:start` still hold late in a long session with compaction off.
5. A message typed after `/harvest:start` or `/harvest:init`, including a long one of several lines.
6. Skills finding each doc through the loader's labels when the paths differ from the defaults.
7. Cross-session messages under the owner's permission mode: delivered or held for approval.
8. How the curator finds the end of the last curation. A git tag is the first idea.
9. A marketplace file at the repo root pointing at `plugin/`, and `--plugin-dir` during development.
10. Auto memory off and idle compaction off in the owner's setup.
11. Plugin evals as a way to check that the skills change behavior as intended.
12. Plugins in cloud sessions, which do not read local settings. This matters only for the future direction.

## Building and evolving harvest

- This repo uses its own kernel with one scope: a loader, a decisions file seeded from this brief, a plan and one state file. Once the decisions file is seeded, this brief is consumed.
- The target is a first version the owner can use in a real project right away. The owner will start a real project beside this one to test it, and you stay on to fix what fails there.
- The plugin has a version, and the repo has a changelog with one entry per version.
- The change rule (decision 22) applies from the first version on.

## Future direction (do not build)

Later, the owner wants to be less in the loop: agents running on the owner's own servers, and a supervisor layer that handles the mechanics (launching sessions, routing, triggering handoffs, approving routine doc diffs). The supervisor does not set direction alone. It discusses direction with the owner, or proceeds and is reviewed from time to time.

harvest must not block this. Four properties keep the door open, and all four are already in the design:

1. Every human action is a named gate with an approver.
2. State lives in files with fixed labels, not in conversations.
3. Verification returns pass or fail.
4. Procedures are skills and agent files, not habits.

One platform fact matters here: a cross-session message cannot approve a permission prompt, so a supervisor would launch and drive sessions headlessly instead of chatting with them.

## Platform facts to verify

Read from the Claude Code docs on 1 December 2026. Check them before relying on them.

- A plugin is a directory with `.claude-plugin/plugin.json`. Skills in `skills/<name>/SKILL.md` run as `/<plugin>:<name>`. Agents in `agents/<name>.md` are named `<plugin>:<name>`. Output styles in `output-styles/<name>.md` appear as `<plugin>:<name>`. Hooks go in `hooks/hooks.json`. [Plugins overview](https://code.claude.com/docs/en/plugins/overview.md), [components](https://code.claude.com/docs/en/plugins/components.md)
- Plugin agents ignore the `permissionMode`, `hooks`, `mcpServers` and `initialPrompt` fields.
- A skill's content enters the conversation when invoked and stays for the session. `$ARGUMENTS` carries the text typed after the command. `disable-model-invocation: true` makes a skill owner-invoked only. [Skills](https://code.claude.com/docs/en/skills.md)
- `claude --agent <name>` runs a whole session as that agent. Its prompt replaces the default system prompt, and `CLAUDE.md` still loads. [Subagents](https://code.claude.com/docs/en/sub-agents.md)
- A custom output style drops Claude Code's built-in engineering instructions unless `keep-coding-instructions: true` is set. `force-for-plugin: true` applies a plugin's style whenever the plugin is enabled. Styles apply to the main conversation and to forks, not to other subagents. [Output styles](https://code.claude.com/docs/en/output-styles.md)
- `CLAUDE.md` loads at session start. Rules in `.claude/rules/` with a `paths` field load when a matching file is read. `autoMemoryEnabled: false` turns auto memory off. [Memory](https://code.claude.com/docs/en/memory.md)
- Cross-session messaging is on by default in recent versions. Sessions are named with `--name` or `/rename`. Delivery depends on both sessions' permission modes, and two sessions answering each other can run up usage. [Cross-session messaging](https://code.claude.com/docs/en/cross-session-messaging.md)
- [Plugin evals](https://code.claude.com/docs/en/plugin-evals.md) exist; their content was not read.
