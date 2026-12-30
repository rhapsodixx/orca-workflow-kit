# Skills

A skill is a text file that tells an agent how to do one kind of step. The workflow names the skill at each step where we use one. This page lists them all, once.

**Optional** means the step is still done by hand when the skill is missing. **Needed** means the agent stops and says so.

| Role              | Step                                               | Skill                                       | What it gives                                                 | Source                                                                | Needed or optional |
| ----------------- | -------------------------------------------------- | ------------------------------------------- | ------------------------------------------------------------- | --------------------------------------------------------------------- | ------------------ |
| All               | Any Orca command                                   | `orca-cli`                                  | The `orca` commands for worktrees, terminals and bots         | [Orca](https://github.com/stablyai/orca), bundled with the app        | Needed             |
| All               | Mail, workers, `worker_done`                       | `orchestration`                             | How to start a worker, send and answer mail, and report back  | [Orca](https://github.com/stablyai/orca), bundled with the app        | Needed             |
| Planner           | New item: questions                                | `mattpocock-skills:grilling`                | A questioning round that walks every branch of a decision     | [mattpocock/skills](https://github.com/mattpocock/skills)             | Optional           |
| Planner           | New item: terms and decisions, after the questions | `mattpocock-skills:domain-modeling`         | A glossary and decision records                               | [mattpocock/skills](https://github.com/mattpocock/skills)             | Optional           |
| Planner, deployer | Anything broken                                    | `agent-skills:debugging-and-error-recovery` | Root cause first, then the smallest fix and how to confirm it | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | Optional           |
| Lead              | Design note                                        | `superpowers:brainstorming`                 | Questions and options that end in a written design            | [obra/superpowers](https://github.com/obra/superpowers)               | Optional           |
| Lead              | Plan                                               | `superpowers:writing-plans`                 | A step-by-step plan with a check for each step                | [obra/superpowers](https://github.com/obra/superpowers)               | Optional           |
| Lead              | Build                                              | `superpowers:test-driven-development`       | Failing test first, then the code                             | [obra/superpowers](https://github.com/obra/superpowers)               | Optional           |
| Lead              | Bug                                                | `superpowers:systematic-debugging`          | Find the cause before any fix                                 | [obra/superpowers](https://github.com/obra/superpowers)               | Optional           |
| Security reviewer | Review                                             | `agent-skills:security-and-hardening`       | A checklist of common weaknesses and fixes                    | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | Optional           |

The skill name is `<plugin>:<skill>`. A lead does not know a skill by itself: the planner names it in the lead's instructions (see `docs/message-formats.md`).

Credit: the Orca skills are by the Orca authors. `superpowers` is by Jesse Vincent and contributors, `mattpocock-skills` by Matt Pocock, `agent-skills` by Addy Osmani. All three are MIT licensed. This kit is not affiliated with them.

How to install them: `docs/setup.md`, step 5.
