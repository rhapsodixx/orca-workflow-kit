# Orca workflow kit

A way to run a small team of AI agents in [Orca](https://github.com/stablyai/orca) on real code, with one human in charge. Orca is a product of its own authors; this kit is not affiliated with or endorsed by them or by Anthropic.

The agents plan, build, review, test and release. The human decides. Every claim an agent makes is checked by a machine. Every important fact is written down, so a crash or a restart loses nothing.

This kit is a set of documents and templates. It holds no code you must run. Copy what you need, then make it yours. Read this page and `docs/security.md` first (about 15 minutes); the other files are reference for when you set up.

## Who this is for

You use Orca with Claude (or another coding agent), and you want more than one agent to work on a project without losing track, without breaking production, and without doing things you did not approve.

You do not need to know our setup. Everything you need is in this folder.

## The first principle

**A durable, human-gated workflow with full automated checks, so the AI's work can be trusted and relied on.**

Every rule serves one of three pillars. When a rule and a pillar disagree, the pillar wins and the rule gets fixed.

| Pillar                  | In plain words                                                                                                                                                                                      | How it is tested                                                                                                                                                                                                                   |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Durable**             | Nothing important lives only in a chat, a session or an agent's memory. If an agent crashes, restarts, loses a mail, or the laptop closes, the next agent reads what is written down and carries on | Every item has a board issue and a status file. Every handoff has an expected-by time. Every job ends in a DONE or FAILED mail. Orca's mail wake-ups, an inbox check in every turn and one wake-up per gate find what fell through |
| **Human-gated**         | The AI proposes and the owner decides. Scope, design, the approved plan, every server change, every deletion outside the pre-approved cleanup list, every deploy and every exception to a rule needs the owner's own words                | Design and plan approvals are recorded on the item. A go is typed by the owner in the chat of the agent that runs the step. This is a prompt rule; for production, back it with a lock only the owner can open (`docs/security.md`)                                     |
| **Checked by machines** | An AI saying "done" proves nothing. Every claim needs a check a machine ran on the exact commit, read by its exit code, not by the last lines of output                                             | Tests written first, with the failing run shown. A gate on the pushed commit. A secret scan on every commit where the hook is installed, and on the git host. Coverage per layer, where "not run" is not a pass                                                                     |

Three questions test any new rule or shortcut:

1. If the session died now, would the next agent know where this stands?
2. Did the owner decide this, in their own words?
3. Which machine check proves it?

A "no" to any of them is a gap. Fix it, or ask the owner.

In this kit, **the owner** is the one human who decides. Replace it with a name in your own bots' soul files if you like.

## The agents

| Agent             | What it is in Orca                                   | Job                                                                                                                                 | Never                                                 |
| ----------------- | ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| Planner           | Bot. Its Home chat is where the owner talks to it    | Asks the questions, opens the issue, starts one lead per item, forwards handoffs, grants gate slots, turns a failed gate into a fix | Writes code, runs a gate, deploys                     |
| Lead              | Orca worker, one per item, in its own worktree       | Owns one item end to end: design note, plan, build (tests first), pull request, fixes                                               | Merges or deploys on its own. Changes scope           |
| Implementers      | Orca workers started by a lead, for big items        | Write the code in the plan                                                                                                          | Work outside the plan                                 |
| Reviewer          | A read-only review worker (or bot) on a strong model | One independent review of a plan or a branch: APPROVE, APPROVE WITH CHANGES or REJECT                                                            | Fixes what it finds                                   |
| Deployer | Bot on the main machine | Starts the full gate on a named commit in an isolated gate user, VM or container, one at a time per machine; cuts the release; deploys after the owner's go; cleans up | Deploys without the owner's go. Fixes a failure. Runs gate code where a deploy key lives |
| Security reviewer | Bot                                                  | Security review of code, SQL and infrastructure, read-only                                                                          | Fixes what it finds. Touches a live system            |

A bigger or riskier item gets a lead on a stronger model, which plans and starts cheaper implementers. A small item gets a lead on a cheaper model that writes the code itself.

```mermaid
flowchart LR
  O([Owner]) -- "idea, answers, approvals" --> P[Planner]
  P <-- "one review" --> R[Reviewer]
  P -. "security review, when needed" .-> S[Security reviewer]
  P <-- "spec / DONE" --> L[Lead]
  L -- starts --> I[Implementers]
  I -- "push, pull request" --> G[(Git host)]
  P <-- "HANDOFF / gate report" --> D[Deployer]
  O -- "go, typed in the deployer's chat" --> D
  G -. "pushed commit" .-> M[Gate machine]
  D -- gate --> M
  M -- "release after go" --> X[(Production)]
```

## The flow of one item

```mermaid
flowchart TD
  A([Owner: idea or bug]) --> B[Planner asks the questions]
  B --> C[Lead writes a design note]
  C --> D{Owner approves the design}
  D -- yes --> E[Lead writes the plan and pushes it]
  E --> F[One review, at most 2 rounds]
  F --> G{Owner approves the plan commit}
  G -- yes --> H[Lead checks the plan is unchanged, builds tests first]
  H --> I[Cheap checks on the lead's machine]
  I --> J[HANDOFF to the deployer with a pushed commit]
  J --> K{Gate, judged by exit code}
  K -- green --> L{Owner types the go to the deployer}
  L -- go --> M[Deploy and health check]
  M --> N[Cleanup, four layers, disk numbers]
  N --> Q[Planner stops finished workers]
  K -- red --> R[GATE FAILED to the lead]
  R --> S[Lead finds the cause and fixes]
  S --> K
  S -- "second failed fix" --> T([Owner decides])
```

Bugs skip the design note. The planner names the cause and the smallest fix, then starts the lead.

## What is in this folder

| Path                                 | What it holds                                                                                                  |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| `README.md`                          | This page                                                                                                      |
| `docs/workflow.md`                   | The steps for each agent, the go rule, durability, machines, the room, cleanup, Orca settings, the plan format |
| `docs/rules.md`                      | Every rule with the reason for it                                                                              |
| `docs/message-formats.md`            | LEAD INSTRUCTIONS, HANDOFF, DONE, GATE FAILED, DEPLOYED, REVIEW and SECURITY REVIEW                                               |
| `docs/security.md`                   | What the agents may do, what can go wrong, and how this setup limits it                                        |
| `docs/skills.md`                     | The skills the agents use: role, step, what each gives, source, needed or recommended                             |
| `docs/setup.md`                      | Setup on a new machine, skills to install, backup and restore, what a copy cannot restore, optional second machines               |
| `templates/souls/`                   | Soul files for the planner, deployer, reviewer and security reviewer, with placeholders                        |
| `templates/CLAUDE.local.template.md` | A project's local rules: the facts the workflow needs                                                          |
| `templates/MEMORY.md`                | An empty memory file for a new bot                                                                             |
| `hooks/pre-commit`                   | A git hook that runs gitleaks on each commit where it is installed                                                                  |
| `.gitignore`                         | Files that must never be committed                                                                             |
| `LICENSE` | MIT |
| `SECURITY.md` | How to report a security problem privately |

Not here, on purpose:

- **Orca's agent hook scripts** (`~/.orca/agent-hooks/`). Orca writes and updates them itself when it starts.
- **Each bot's `AGENTS.md`, `CLAUDE.md` and `bot.json`.** Orca writes them when you create the bot. Keep Orca's copies.
- **Memory, notes, journals and tools of a real bot.** They hold project facts. Start with the empty template and let your bots fill it.

## Quick start

1. Read `docs/security.md` first. Decide what your agents may touch.
2. Follow `docs/setup.md`: the main machine, then one project (local rules, worktree link, secret scan, branch protection, gate isolation).
3. Give the planner one small item. Watch the flow once from end to end before you give it a big one.

## Words used here

| Word | Meaning |
| --- | --- |
| Bot | A long-lived Orca agent with its own folder, soul and memory |
| Worker | A short-lived Orca agent started for one task, usually in its own git worktree |
| Home chat | A bot's own chat, where the owner talks to it |
| Room | An Orca bot group: one chat that several bots on the same computer share |
| Replies | The room setting that picks which bot answers a post with no `@` |
| Soul | `SOUL.md`: who a bot is, what it does and never does |
| Item | An Orca card on a bot's Home that tracks one piece of work. "Needs you" marks one that waits on the owner |
| Board | The project's issue board, the only task list |
| Lane | One item's work: its lead, worktree, branch and gate |
| Gate | The full check suite run on a pushed commit before merge or release |
| Gate slot | Permission to run a gate on a machine; one at a time |
| Go | The owner's typed approval for one step that changes a server, deletes or deploys |
| Remote Orca Server | A second computer that Orca on the main machine can run agents on |

## No warranty

Provided as is, without warranty of any kind (see `LICENSE`). Agents run real commands with your logins. You are responsible for what your agents do. Read `docs/security.md` before you start.

Checked against Orca CLI 1.4.326. Setting names in Orca's app may differ in other versions.

## Make it yours

- Rename the bots. Keep one job per bot.
- Put your own name, time zone and writing rules in each soul file (the `{{...}}` placeholders).
- Write your project facts: main branch, board, gate command, gate machine, test commands, cleanup lines, release steps.
- Pick your models. Use a strong model where mistakes are costly (design, review, security), a cheaper one elsewhere.
- Decide when a security review is required. This kit offers two choices in `docs/workflow.md`; pick one and write it in the project facts.
- Set the review round limit and the failed-fix limit. The defaults are 2 and 2.
- Add a rule only with its reason. Remove a rule when its reason is gone.
