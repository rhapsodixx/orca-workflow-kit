# Setup, backup and restore

Checked with Orca CLI 1.4.326 on macOS. App menu names may differ in other versions.

## Set up the main machine

1. **Orca.** Install it from [its releases](https://github.com/stablyai/orca/releases). The `orca` command ships inside the app; on a Mac it is in `/Applications/Orca.app/Contents/Resources/bin`. Put that folder on your `PATH`, then check with `orca --version`.
2. **Agent CLI.** Install Claude Code (or another agent Orca supports) and sign in.
3. **gitleaks.** On a Mac: `brew install gitleaks`. Elsewhere: your package manager, or a release from [its project](https://github.com/gitleaks/gitleaks/releases) after checking its checksum. Check with `gitleaks version` (v8.19 or later).
4. **The kit**, where the agents read it. From this kit's folder:

   ```sh
   mkdir -p ~/.claude/orca-kit
   cp docs/workflow.md docs/rules.md docs/message-formats.md docs/security.md ~/.claude/orca-kit/
   cp templates/CLAUDE.local.template.md ~/.claude/orca-kit/
   ```

5. **Skills.** The full list, with roles and steps, is in `docs/skills.md`. Install them on every machine where a lead runs, and on the main machine.
   - Needed, Orca's own: `orca skills install --skill orca-cli --skill orchestration`
   - Recommended, as Claude Code plugins. `superpowers` and `mattpocock-skills` come from Anthropic's official marketplace, which Claude Code adds in its first interactive session (on a machine without one, run `claude plugin marketplace add anthropics/claude-plugins-official` first):

     ```sh
     claude plugin install superpowers@claude-plugins-official
     claude plugin install mattpocock-skills@claude-plugins-official
     claude plugin marketplace add addyosmani/agent-skills
     claude plugin install agent-skills@addy-agent-skills
     ```

   Check with `claude plugin list`. Sources: [obra/superpowers](https://github.com/obra/superpowers), [mattpocock/skills](https://github.com/mattpocock/skills), [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills). Claude Code's [plugin guide](https://code.claude.com/docs/en/discover-plugins) has the rest.

   **Trust.** A skill is text that steers an agent, so read it before you install it, and pin or review updates: turn off auto-update for the marketplace in `/plugin`, and run `claude plugin update <plugin>@<marketplace>` only after you read what changed.

6. **Bots.** Create `planner`, `deployer` and `security` in the Orca app, on this machine. (An agent can also propose one with `orca bot create --offer --name planner --purpose "<one sentence>"`; it exists only after you accept the card.) Orca makes `~/.orca/bots/<name>/` with its own `bot.json`, `AGENTS.md`, `CLAUDE.md` and a starter `SOUL.md`. Keep the first three. Check each bot's folder name with `ls ~/.orca/bots` (it can differ from the name) and use that folder below. Pick each bot's agent and model: `orca bot set --bot planner --agent claude --model <model id>`. A `reviewer` bot is optional; by default the planner starts a review worker.
7. **Souls and memory.** For each bot (template names: `planner`, `deployer`, `security`, `reviewer`). This replaces Orca's starter `SOUL.md`:

   ```sh
   cp templates/souls/<template>.SOUL.md ~/.orca/bots/<name>/SOUL.md
   cp templates/MEMORY.md ~/.orca/bots/<name>/MEMORY.md
   mkdir -p ~/.orca/bots/<name>/memory
   ```

   Replace every `{{...}}`. Find what you missed: `grep -rn '{{' ~/.orca/bots/*/SOUL.md`.

8. **Orca settings** from the table at the end of `docs/workflow.md`.

## Set up each project

1. **Local rules.** Copy `templates/CLAUDE.local.template.md` to the project's main checkout as `CLAUDE.local.md` and fill in the facts. Add `CLAUDE.local.md` to the project's `.gitignore`, then commit and push that change before Orca makes the first worktree (otherwise a worktree can commit the link, which shows your home path).
2. **Worktrees see the rules.** `CLAUDE.local.md` is git-ignored, so a new worktree does not have it, and its lead would run without the workflow. The first time Orca makes a worktree for the project, it asks for a setup script. Put this line first (use the real path):

   ```sh
   ln -sf "<main checkout>/CLAUDE.local.md" CLAUDE.local.md
   ```

   Then add what the tests need (installs, a local database). Set the project to run setup by default (or approve its setup commands in Orca). The planner starts each lead with `--worktree new-top-level --setup run`. Check in the first worktree: `ls -l CLAUDE.local.md`.

3. **Secret scan.** Install the hook as `docs/security.md` says ("The pre-commit hook"). Turn on the git host's secret scanning or push protection too.
4. **Branch protection.** On the git host, protect the main branch: pull request required, the owner's approval required, no direct pushes, no force pushes, bots cannot approve. The bots push with their own git host identity (a machine account, or an app with write access to the repo only, no admin), so the owner's approval counts. With one account the owner is the author and cannot approve, so turn on "Do not allow bypassing" only after the bots have their own identity.
5. **Gate isolation.** Make the gate run as a separate user, in a VM or in a container that holds no deploy key, production secret or push token. If the gate needs Docker, use a VM or a rootless Docker of the gate user: Docker access is root access. Write its command in the project facts. Keep the deploy secret where only the owner can release it (`docs/security.md`, "The safe setup").
6. **Room (optional).** Make an Orca bot group with the planner and the deployer, and set **Replies** to the planner.

## Back up your setup

Keep a **private** git repo with this layout, and install the hook in it too.

| Folder in the backup                 | Comes from                                                                   |
| ------------------------------------ | ---------------------------------------------------------------------------- |
| `bots/<name>/`                       | `~/.orca/bots/<name>/` without `bot.json`, `AGENTS.md`, `CLAUDE.md` (Orca's) |
| `orca-kit/`                          | `~/.claude/orca-kit/`                                                        |
| `projects/<project>/CLAUDE.local.md` | each project's main checkout                                                 |

```sh
B=~/path/to/your-backup   # your private backup repo
for b in planner deployer security reviewer; do
  [ -d ~/.orca/bots/$b ] || continue
  mkdir -p "$B/bots/$b"
  rsync -a --exclude bot.json --exclude AGENTS.md --exclude CLAUDE.md \
    --exclude '*.log' --exclude '*.png' --max-size=200k \
    ~/.orca/bots/$b/ "$B/bots/$b/"
done
mkdir -p "$B/orca-kit"
rsync -a ~/.claude/orca-kit/ "$B/orca-kit/"
for p in "$HOME/code/app-one" "$HOME/code/app-two"; do   # your main checkouts
  mkdir -p "$B/projects/$(basename "$p")"
  cp "$p/CLAUDE.local.md" "$B/projects/$(basename "$p")/"
done
gitleaks dir "$B" --redact
```

Review the change before you commit. Leave out logs, screenshots, database dumps, token folders, and any file with an address or a secret.

## Restore from the backup

On the new machine, do "Set up the main machine" steps 1 to 3, 5, 6 and 8 (the bots exist in Orca). Then, from the backup repo's folder:

```sh
for b in planner deployer security reviewer; do
  [ -d bots/$b ] || continue
  mkdir -p ~/.orca/bots/$b
  rsync -a --exclude bot.json --exclude AGENTS.md --exclude CLAUDE.md \
    bots/$b/ ~/.orca/bots/$b/
done
mkdir -p ~/.claude/orca-kit
rsync -a orca-kit/ ~/.claude/orca-kit/
# After you clone each project:
# cp projects/<project>/CLAUDE.local.md <main checkout>/
```

Then "Set up each project" steps 2 to 6.

## What a copy cannot restore

| What                                         | How to make it again                                                                                                      |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Agent hook scripts                           | Orca writes them in `~/.orca/agent-hooks/` when it starts. Do not back them up or edit them                               |
| A bot's `bot.json`, `AGENTS.md`, `CLAUDE.md` | Orca writes them when you create the bot                                                                                  |
| Connectors                                   | Reconnect them in Orca. Keep them off until you decide                                                                    |
| Automations                                  | Nothing is standing. The planner and the deployer create one-time wake-ups themselves. Check with `orca automations list` |
| Room and items                               | Re-create the room and set **Replies**. Re-open open work from the board issues and status files                          |
| Chats                                        | Not restorable. What matters is in issues, status files and memory                                                        |
| Logins                                       | Sign in again on each machine. Nothing secret is in the backup                                                            |

## A second machine (optional)

A second computer can run full gates, so the laptop that runs the agents stays fast. All bots, the deployer included, stay on the main machine.

1. Install Orca there and run it as a Remote Orca Server, reachable only on a private network (a VPN or tailnet), never on a public port: `orca serve --bind <private address> --refuse-public`, or the app's menu.
2. Pair it from the main machine: Settings, Remote Orca Servers, or `orca environment add --name <name> --pairing-code <code>`.
3. Sign in there with that machine's own logins. Copy the kit to its `~/.claude/orca-kit/`.
4. Make the isolated gate user, VM or container there, and name the machine and the gate command in the project facts.
5. The deployer starts the gate there, for example through a worker (`orca orchestration worker-start --on <name> --worktree new-top-level --repo <selector> --agent claude --spec-file <file>`) whose only job is to run the gate command and report its exit code.

A setup script for a headless Linux gate server is specific to that server, so it is not in this kit. Such a script usually has these stages, each run after the owner's go: an unprivileged user for Orca; tools from the distribution's packages or checked downloads; Orca bound to the private network address only (looked up at run time, never written in the file) with a firewall that allows nothing else in; a user service that starts Orca at boot; logins typed by the owner by hand; and a read-only check mode.
