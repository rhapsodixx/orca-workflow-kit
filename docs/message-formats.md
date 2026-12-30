# Message formats

Every message is plain text with fixed field names, so the next agent can read it without guessing. Put long output in a file and give its path. Never put a secret, a server address or customer data in a message.

## LEAD INSTRUCTIONS (planner to lead)

A lead does not know a skill by itself, so the planner names each one in the instructions it gives, at the step that uses it.

```text
LEAD INSTRUCTIONS from planner
Project: <name>   Issue: #<n>   Kind: feature | bug
Do: <one sentence>
Questions and answers: <the grilling result, or a path to it>
Skills (call each with the Skill tool, at its step):
- Design note: superpowers:brainstorming. Write the note to <plan notes folder>/<date>-<slug>-design.md and build nothing. (Not for a bug.)
- Plan: superpowers:writing-plans, in the plan format of workflow.md. (Not for a bug.)
- Build: superpowers:test-driven-development
- Bug: superpowers:systematic-debugging. The planner has named the cause and the smallest fix: check them.
Expected by: <time in the owner's time zone>
Report back to: planner
```

A feature gets the design, plan and build skills. A bug gets the build and bug skills.

## HANDOFF (planner to deployer, reviewer or security reviewer)

```text
HANDOFF from planner
Project: <name>   Plan: <plan path>   Issue: #<n>
Do: <one sentence>
Commit: <full sha on the remote>   Branch: <branch>
Gate: full | fast | <named>
Expected by: <time in the owner's time zone>
Owner runs: <by hand, or "none">
Report back to: planner
```

The receiver replies to this HANDOFF's message id (`orca orchestration reply --id <msg_id>`): first `Started <time>, expected by <time>`, then the result (DONE, GATE FAILED or DEPLOYED). Each reply wakes the sender. Never send a result as `--type status`: a status wakes no one.

## DONE (lead, implementer or deployer)

```text
DONE from <lead or deployer>
Plan: <plan path>
Result: done | partly done | blocked
Checks: <what passed, what failed, with output; the failing run of the tests written first>
Coverage: <per layer the lane touches (for example api, web, e2e): passed | failed | not run | not measured>
Plan commit: <the approved plan commit the build started from>
Owner must run: <or "none">
Open: <questions, deviations, defaults taken, or "none">
Cleanup: <what was removed, disk state after>
```

## GATE FAILED (deployer)

```text
GATE FAILED from deployer
Project: <name>   Commit: <sha>   Machine: <gate machine>   Gate: <mode>, exit <code>, <seconds> s
Failed step: <the gate step that failed>
Failed tests:
- <test id>: <one-line error>
Evidence: <10 to 30 lines of the real output, secrets removed>
Likely cause: <file:line, and why; "unknown" if unknown>
What to fix: <the smallest change that should make it pass; a suggestion, not a plan>
Flaky?: <yes, re-ran once and it passed | no, failed twice | not re-run>
Cleanup: <gate worktree and containers removed: yes or no>
```

## DEPLOYED (deployer)

```text
DEPLOYED from deployer
Project: <name>   Version: <tag>   Time: <time>
Go: typed by the owner in deployer's chat at <time>
Health: <health check output, without host details>
Rollback ready: <image or tag>
Record: <where the install record was written>
```

## REVIEW (reviewer)

```text
REVIEW from reviewer
Plan: <path>   Commit read: <sha>
Verdict: APPROVE | APPROVE WITH CHANGES | REJECT
Findings (most severe first):
1. <blocker | major | minor> <file:line or plan section>: <what is wrong>. Evidence: <what I read>. Change: <the smallest fix>.
Wrong facts: <fact, where the truth is>, or "none"
Rollback gaps: <or "none">
```

## SECURITY REVIEW (security reviewer)

```text
SECURITY REVIEW from security
Scope: <paths / commit sha / query / config>   Depth: quick | focused | full
Skills used: <names>
Verdict: OK | FIX BEFORE MERGE | FIX BEFORE DEPLOY | BLOCKER
Findings (most severe first):
1. <critical | high | medium | low> <file:line>: <what is wrong>. Who is harmed: <who and what they lose>. Path: <attacker input to impact, preconditions>. Evidence: <what I read>. Fix: <the smallest change>. Ref: <CWE or rule>
Not confirmed: <candidates and what would confirm them>, or "none"
Out of scope / not reviewed: <list>
```

A finding needs a path from an attacker's input to a harm. Without that path it goes under "Not confirmed".

## Status file (lead)

`<plan notes folder>/<date>-<slug>-status.md`, updated at every step:

```markdown
# <item> status

| Time   | Step   | State                       | Next | Waiting on |
| ------ | ------ | --------------------------- | ---- | ---------- |
| <time> | design | done, approved by the owner | plan | none       |
```
