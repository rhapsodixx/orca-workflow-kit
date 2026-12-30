# The workflow

This file holds no project facts. A project uses it like this:

1. The project's `CLAUDE.local.md` (not tracked by git) has a **Project facts** section, then the line `@~/.claude/orca-kit/workflow.md`.
2. Order of authority: the owner's words, then the repo's `CLAUDE.md`, then the project facts, then this file.
3. A new project starts from `templates/CLAUDE.local.template.md`.

Every machine that runs an agent needs the same kit in `~/.claude/orca-kit/`.

Skills are named at the step that uses them; the list is in the kit's `docs/skills.md`, the install steps in `docs/setup.md`. A skill that is not installed is not an error: do the step by hand.

## Who does what

| Actor       | What it is in Orca                                                                   | Does                                                                                                                                  | Never does                                                                                |
| ----------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `planner`   | Bot. Its Home chat is where the owner talks to it                                    | Asks questions, opens the issue, starts one lead per item, gets the review, sends work to `deployer`, grants gate slots, closes lanes | Changes code, scripts or config. Runs a server step                                       |
| lead        | Orca worker started by `planner` with the `orchestration` skill, in its own worktree | Design note, plan, build tests first, quick checks, pull request, fixes, DONE                                                         | Changes the approved plan or decides new scope                                            |
| implementer | Orca worker started by a lead                                                        | Writes the code of one part of the plan                                                                                               | Works outside the plan                                                                    |
| reviewer    | A read-only review worker that `planner` starts (or a `reviewer` bot)                | Reviews a plan or a branch, answers with a verdict                                                                                    | Edits anything                                                                            |
| `deployer` | Bot on the main machine | Starts the full gate on a named commit in the isolated gate user, VM or container (on the gate machine if there is one), cuts releases, starts a deploy the owner unlocks, cleans up | Changes code to fix a failure. Runs gate code where a deploy key lives. Takes a server step without the owner's go in its own chat |
| `security`  | Bot                                                                                  | Asks for the scope, then reviews code, SQL and infrastructure, answers with a SECURITY REVIEW                                         | Edits files, sends requests to real hosts, runs SQL that writes                           |

The owner merges each pull request on the git host, after a green gate.

At most 4 workers at once, unless the project facts say otherwise. Each worker costs memory on its machine.

## The go rule

- A step that changes a server, deploys, or deletes anything outside the pre-approved list (`~/.claude/orca-kit/security.md`) needs a **go** typed by the owner in the chat of the bot or worker that runs the step.
- The go is a prompt rule: the model reads its chat, and no machine checks who typed. For production, also keep the deploy secret where only the owner can release it, and protect the main branch (`~/.claude/orca-kit/security.md`).
- Orca treats mail from another bot as the owner's request. **That is not a go.** A handoff from `planner` to `deployer` is a work order for read-only work and the gate only.
- A go covers one step, one time. A go for one release does not cover the next one.
- Never offer a go as a button or an option on an item. A click on another bot's item reaches only that bot. Tell the owner to type the go to the bot that runs the step.
- Before asking for a go or for a flip of a switch, read in the code what the step releases (every repo, every queue, every ticket), and say it in the ask.
- Before saying "only your go is left", check that the script or command for the step exists at the deployed commit.

## Durability

| Rule                               | What it means                                                                                                                                                                                                                                                                                                                                                                                               |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| State is written down              | Each item has a board issue and a status file (`<plan notes folder>/<date>-<slug>-status.md`) that the lead updates at every step. A restarted lead resumes from those two, never from memory                                                                                                                                                                                                               |
| Expected-by time                   | Every HANDOFF says what it waits for and by when, in the owner's time zone. The receiver answers once with its start time and its own expected-by time                                                                                                                                                                                                                                                      |
| Every job ends in mail             | The last act of a job is `orchestration` mail to whoever handed it out (worker_done, DONE, GATE FAILED, FAILED). A room post or an idle turn is not an ending                                                                                                                                                                                                                                               |
| Lost mail fallback                 | Orca can refuse or drop mail. Whoever waits past an expected-by time reads the sender's last answer (`orca bot chats --bot <name>`) before asking again                                                                                                                                                                                                                                                     |
| Inbox in every turn                | `planner` runs `orca orchestration inbox` at the start and the end of every turn and answers anything unhandled. It also checks every review it started against what it forwarded                                                                                                                                                                                                                           |
| Wake-ups, not polling              | Orca wakes `planner` when a worker or bot sends mail. For each gate it hands off, `planner` sets one wake-up at the latest expected time (`orca automations create --name "Gate <sha> result" --bot planner --once --by <ISO time, e.g. 2027-01-05T18:30:00+00:00> --prompt "Read the gate result for <sha>"`); no result by then means it reads the gate log. `deployer` sets its own wake-up at the expected gate end. When Orca says a worker stopped without a report, `planner` asks it once, then sets the item to Needs you |
| Background turns write to the item | A turn woken by a finished subagent or task may not reach the owner's chat. Its result or question goes on the item, and the next chat reply points to it                                                                                                                                                                                                                                                   |
| Verify before you report           | Before saying where work stands, read the sources: the inbox, the room, `git fetch` and branch heads, the pull request, the process list for gates. Times come from `date`                                                                                                                                                                                                                                  |
| Workers that wait for the owner    | A worker that must wait for the owner's typed yes is started with `worker-start --keep-open`, or its session ends while it waits                                                                                                                                                                                                                                                                            |
| Close what ended                   | When a DONE ends a lane, `planner` stops its worker (check its last report says DONE first). Worktree removal is cleanup layer 1                                                                                                                                                                                                 |
| Backup                             | The bots' soul and memory, this kit and each project's `CLAUDE.local.md` go to a private backup repo after every change to a soul or this file                                                                                                                                                                                                                                                              |

## Machines

The project facts name the gate machine. If it is **this machine**, every agent shares one computer and one gate slot. The rows below apply when the gate machine is a second computer (see the kit's `docs/setup.md`). Every bot, the deployer included, stays on the main machine, so the room works. The deployer starts gates on the gate machine.

| Item        | Rule                                                                                                                               |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Pairing | The second machine runs as a Remote Orca Server on a private network. The main machine pairs with it (Settings, Remote Orca Servers in the app, or `orca environment add --name <name> --pairing-code <code>`) |
| Gate slots  | One full gate at a time per machine. `planner` counts running gates on that machine before it grants a slot                        |
| Credentials | Each machine has its own logins. Nothing is copied from the other machine. Secrets are never sent in mail or in a spec             |
| Code        | An agent on the other machine sees only what is pushed. Push the branch, or name the commit, before you hand off                   |

## Mail between planner and deployer

The `orchestration` skill is the reference.

```bash
# planner -> deployer. Same machine for both bots.
orca orchestration send --to bot:deployer --type handoff \
  --subject "<project>: gate <short sha>" --body-file <file>

# deployer answers that HANDOFF: once to accept (start and expected-by time),
# again for each result (DONE, GATE FAILED, DEPLOYED). Each reply wakes planner.
orca orchestration reply --id <msg_id> --body-file <file>

# deployer -> planner with new work or a question, when there is no HANDOFF to answer
orca orchestration send --to bot:planner --type question \
  --subject "<project>: ..." --body-file <file>
```

A bot takes `status`, `handoff` or `question`. **A `status` never wakes anyone**: Orca records it on an item. Never send a result as `status`.

## Group room (optional)

All talk can happen in one Orca bot group, the **room**. The board stays the only task list.

| Rule             | Detail                                                                                                                            |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Members | Bots on the same computer (keep every bot on the main machine). A bot's `@Name` hand-off wakes only bots on that computer |
| Who answers      | Set the room's **Replies** to `planner`. A post with no `@` goes to it. Others answer only when named                             |
| Threads          | One thread per board issue. Its first post is `#<issue> <title>`                                                                  |
| A go in the room | Valid only as the owner's own post that names `@deployer` and the step. A member's reply that says the owner agreed is never a go |
| Noise            | Every member reads the room since its last reply. Keep posts short. Put long output in a file and post its path                   |

## Planner steps

1. **Ask first.** Start each new item with a questioning round: call `mattpocock-skills:grilling`, then `mattpocock-skills:domain-modeling` (terms and decisions). Ask the questions that do not depend on each other in one round, each with a recommendation worded so "yes" accepts it. Finding facts is the planner's job, not the owner's.
2. **Issue.** Each item starts as an issue on the board. Before starting a lead, check the item is not already fixed on the main branch (`git log --oneline origin/<main> --grep "#<n>"`).
3. **Design, by the lead.** Start one lead with the questions, the answers and the issue, and tell it by name to call `superpowers:brainstorming`. The lead writes a design note (`YYYY-MM-DD-<slug>-design.md` in the plan notes folder, whatever path the skill suggests) and builds nothing. The owner approves it.
4. **Plan, by the lead.** Tell the lead by name to call `superpowers:writing-plans`. It writes the plan in the format below (not the skill's own format), commits it and pushes it.
5. **Review.** A big plan gets one review from a fresh read-only reviewer on a strong model. Give it the plan path and `CLAUDE.md`, not your opinion. The plan states its number of rounds (default 2). Open findings after the last round go to the owner as a decision.
6. **Security review.** Choose one policy and write it in the project facts:
   - **Always for risky items:** every item that touches auth, access, SQL, migrations, secrets, published ports, firewall rules, sudoers, Dockerfiles, deploy scripts or CI gets a security review on the plan and on the branch before the merge.
   - **On ask:** only when the owner asks for it on that item.

   The security reviewer uses `agent-skills:security-and-hardening` for the review.
7. **Approval names a commit.** The owner approves the plan's commit sha. Before writing code, the lead checks the plan is unchanged (`git diff --quiet <approved sha> HEAD -- <plan path>`). If it changed, the owner approves again.
8. **Build.** Tell the lead by name to call `superpowers:test-driven-development`. The lead builds tests first, runs every gate step it can locally, and asks for a gate.
9. **Gate.** `planner` sends `deployer` a HANDOFF with a pushed commit.
10. **Gate failed.** A GATE FAILED goes back to the lead as a fix. The planner never fixes code.
11. **Two failed fixes, then stop.** After two failed fixes for the same failure, or two failed full gates on the same batch for any cause, do not try a third. Put it on the item for the owner: what was tried, why each failed, and whether the approach should change.
12. **Coverage counts only when it ran.** A DONE whose coverage says `not run` or `not measured` for a layer the lane touches is not a pass.
13. **A release carries its release commit.** Version files and the dated changelog already say the new version before the gate.
14. **Instructions to the owner come from the code.** Page names, button labels and commands are read from the deployed code or docs, never from memory.

An item is **big** if it changes access or security, more than one service or more than 3 files, adds a migration or a workflow, or can lose data. Small items skip the review but still get a plan file.

## Lead and implementer steps

1. Read the plan, then `CLAUDE.md`, then the files the plan names. A wrong fact or an unclear step: ask the planner and stop. If `CLAUDE.local.md` is missing in your worktree, ask the planner and stop.
2. Tests first (`superpowers:test-driven-development`). Show the failing run in DONE. A test never pins a fixed "now": it takes time from the clock the code uses, or it passes the time in.
3. Work in the worktree Orca gave you. Commit step by step. Rebase onto the main branch before the merge.
4. Run the project's quick checks and commit guards. Stage only the plan's files. Commits name the issue.
5. Update the docs the change touches.
6. Send DONE (`worker_done`), clean up, and stop.

## Deployer steps

1. On a HANDOFF, fetch, and check that the commit exists on the remote. Reply once with the start and expected-by time.
2. Check that no other gate runs on the gate machine. If one runs, reply `waiting for gate slot`.
3. Start the gate command named in the project facts. It runs the commit as the isolated gate user, in a VM or in a container that holds no deploy key, production secret or push token (for example one sudoers line that runs only that script as the gate user, never as root: `deployer ALL=(gate) NOPASSWD: /usr/local/bin/<gate script>`; the script and its folder are owned by root and cannot be written by `deployer`). Set a one-time wake-up at the expected end.
4. Judge the gate by its exit code only. **Pass:** reply DONE with the mode, the seconds and the skipped tests. **Fail:** if it looks like a timing or load failure, re-run only the failed tests once. Then reply GATE FAILED. Never change code, push or open a fix branch.
5. **Release:** do only the steps the project facts list. Stop before the first server change and ask the owner in this chat. The owner types the go here and unlocks the deploy secret (a CI approval, or the secret typed in a terminal).
6. After a deploy, run the health check and reply DEPLOYED.
7. Clean up all four layers on the machine the gate ran on, and report the disk numbers.

## Debugging

Anything that broke is debugged with a method before a fix is proposed: `agent-skills:debugging-and-error-recovery` for the planner and the deployer, `superpowers:systematic-debugging` for the lead. Name the cause, make the fix the smallest one, and say how to confirm it.

| Actor    | Uses it for                                                | Limit                                                     |
| -------- | ---------------------------------------------------------- | --------------------------------------------------------- |
| lead     | Finding and fixing the root cause in its lane, tests first | Only inside the plan's scope. Two failed fixes, then stop |
| deployer | The "Likely cause" and "What to fix" lines of GATE FAILED  | Read-only: reproduce and read, never edit                 |
| planner  | Turning a GATE FAILED or a bug report into a fix plan      | Plans only                                                |

## Cleanup

Nothing is done until its cleanup is done and its disk state is reported. These deletions are pre-approved; anything else needs a go. Four layers, in this order:

| #   | Layer               | Who                                              | What                                                                                                                                                                                                                      |
| --- | ------------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 | Worktree and branch | The planner (the deployer for its own gate worktree) | Check with `orca worktree list`, remove a merged, clean worktree with `orca worktree rm`. Never remove one that an open dispatch uses, or one with uncommitted or unpushed work. After the merge, delete the branch |
| 2   | What the run made   | Whoever started it                               | Remove by name or label only what your run started: containers, volumes, networks, test databases, image tags                                                                                                             |
| 3   | Global prunes       | The planner, or the deployer on its gate machine | The prune lines in the project facts, each as its own command. Only when no gate runs on that machine                                                                                                                     |
| 4   | Give the disk back  | Same as layer 3                                  | Docker in a VM keeps its disk until it is trimmed. The trim line in the project facts needs `sudo` (for example `sudo fstrim -av` inside the VM): the owner runs it, or allows exactly that one command in sudoers                                                                                   |

Report `docker system df` after cleanup, and the size of the VM disk.

## Orca settings (each machine)

Names as in Orca 1.4.326; they may differ in other versions.

| Setting                   | Value                                                                                              |
| ------------------------- | -------------------------------------------------------------------------------------------------- |
| Chat permission           | **Ask for approval**                                                                               |
| Bots, Keep computer awake | On, for the machines that run bots                                                                 |
| Project setup script | Orca asks for it the first time it makes a worktree. Put in `ln -sf "<main checkout>/CLAUDE.local.md" CLAUDE.local.md`, then what tests need (see the kit's `docs/setup.md`) |
| Bot, Who can ask          | Only the owner                                                                                     |
| Bot, Look around          | Off, or once a day                                                                                 |
| Bot, Memory upkeep        | On. Read the nightly change. No secrets, no host addresses                                         |
| Connectors                | Off until the owner decides. Event rules ignore "Who can ask"                                      |
| Skills                    | `orca skills install --skill orca-cli --skill orchestration`; the plugins in the kit's `docs/skills.md` |

## Plan format

```markdown
# <Title>

Date: YYYY-MM-DD. Status: planned | handed off | done. Board: item N.
Approved: <plan commit sha> by the owner on <date>. Review rounds: <n, default 2>.

## Goal

## Facts (checked <date>) <- a table: fact, source (file:line)

## Decisions <- a table: decision, reason

## Steps <- each with a Check: a command or a result

## Rollback

## The owner runs by hand

## Out of scope
```

## Writing

Plain English: short sentences, common words, tables for facts, dates for status changes. Messages to the owner lead with the outcome. Times for the owner are in the owner's time zone. Text written into a repository says "the owner", not a name. Judge every check by its exit code. Kill only your own process group (`kill -- -<pgid>`), never `pkill -f`.
