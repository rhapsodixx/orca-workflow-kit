# Local rules for {{PROJECT_NAME}}

Not tracked by git (list `CLAUDE.local.md` in `.gitignore`). Holds the facts the workflow needs. No secrets, no server addresses.

## Project facts

| Fact | Value |
| --- | --- |
| Owner's name | {{OWNER_NAME}} |
| Owner's time zone | {{TIME_ZONE}} |
| Main branch | {{MAIN_BRANCH}} |
| Board | {{BOARD}} (the only task list) |
| Plan folder | {{PLAN_FOLDER}} (for example `docs/plans/`) |
| Plan notes folder | {{PLAN_NOTES_FOLDER}} (design notes, status files, review results) |
| Gate machine | this machine, or {{GATE_MACHINE}} |
| Full gate command | {{GATE_COMMAND}} (runs as the isolated gate user, VM or container: no deploy key, production secret or push token) |
| Deploy unlock | {{DEPLOY_UNLOCK}} (how the owner releases the deploy secret, for example a CI approval) |
| Quick checks | {{QUICK_CHECKS}} (lint, unit tests, the gate steps a lead can run locally) |
| Commit guards | gitleaks pre-commit hook (committed in `.githooks/`), {{OTHER_GUARDS}} |
| Max workers at once | 4 |
| Review rounds | 2 |
| Security review policy | always for risky items, or on the owner's ask |
| Release steps | {{RELEASE_STEPS}} (version files, changelog, tag, deploy command, health check) |
| Deploys on merge | yes or no. If yes, a merge is a production deploy and needs the owner's go |
| Shared resources | {{SHARED_RESOURCES}} (for example a shared test database; only the planner manages them) |
| Prune lines | {{PRUNE_LINES}} (one command each, for example `docker image prune -f`) |
| VM disk trim | {{TRIM_LINE}} |
| VM disk to report | {{VM_DISK_PATH}} |

## Project rules

Add a row only with the owner's decision and its reason.

| Rule | Decision and reason |
| --- | --- |
| | |

@~/.claude/orca-kit/workflow.md
