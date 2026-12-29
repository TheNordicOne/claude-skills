# Agents and git

## The repo decides how git is used

Which branch work starts from and lands on, whether there are worktrees or feature branches, rebase or merge, pushes and pull requests: all of that differs per repo. Take it from the project's `CLAUDE.md` and `docs/design.md`, and from the owner's own rules. If neither says it, look at the branches and recent history, ask the owner once, and write the answer down ([project-facts.md](project-facts.md)). Never assume `main`.

What stays the same in every repo:

- **One place per unit of work.** All parts come together there, named with a short slug of the target, and nothing visible lands on the shared branch before the owner has approved it.
- **Agents never share a working copy.** Each parallel agent gets its own, taken from the unit's current state. Integrate finished parts one at a time, then remove that agent's copy and branch in the same step.
- **Before landing,** bring the unit up to date with its target branch, check the test and setup changes that arrived meanwhile, and rerun the affected tests.
- Other sessions may work in the same repo. Stage only your own files by path, and leave their worktrees and branches alone.
- Worktrees live outside the checkout, and `.gitignore` is not changed to make room for them.
- Never bypass hooks or merge settings the repo enforces.

## Rounds

- Split the work into parts with disjoint file sets. Run independent parts in parallel; serialize only for real dependencies or file and port collisions. The owner's limits on the number of agents and their models apply.
- After each implementer, an independent reviewer gets the diff and the owner's decisions only, not your conclusions. Pick reviewers by what the diff touches (list in `SKILL.md`).
- Triage findings as in [discussing-differences.md](discussing-differences.md). Fixes go back to the implementer and get a second review of the fix.
- Never send an agent to review or change outdated code. Update its branch first.
- Stop agents as soon as they have no more work.

## Watching agents

- While agents run, check on them every 20 to 30 minutes and nudge any that is idle without a report.
- Before passing on "waiting for tests", check that the agent's run exists. Agents have sat idle waiting for runs that had already ended.

## Brief contents

Every implementer brief contains only its own part:

- the target, the snapshot path, and the owner's decisions, quoted in the owner's words and kept apart from your own calls;
- the agent's file set and branch; bugs elsewhere are reported to you, never fixed in another agent's files;
- the skills to load (table in `SKILL.md`) and the rules from [building.md](building.md), [ui-rules.md](ui-rules.md) and [copy.md](copy.md) that apply, always including the text size and the ban on arbitrary limits;
- that behaviour differences from the design are held and reported, never settled;
- that the DS may contain components the code lacks on purpose;
- tests in the foreground, and the lock below where the project needs one;
- no browser checks: those happen on the integrated work ([checking.md](checking.md));
- for an experiment: "first tryable version only", no polish until the owner approves the approach.

## Tests

- No fixed waits. Wait on real outcomes or use fake clocks (`nordic-workflow:testing-principles`). No forced change detection, no reaching into internals.
- During development run only the affected projects or specs. After a batch has had its full run, later changes run only the tests they affect.
- A pure style change gets no test run; the look in the browser covers it.
- Agents run tests in the foreground, never as background tasks.
- Where several sessions share containers, databases or ports, heavy runs go one at a time under a lock (`flock -o <lock file> <command>`, with the path from `docs/design.md`). One session's container start can break another's end-to-end run; `-o` keeps processes the command leaves behind from holding the lock.

## Cleanup

At the end, no worktree, branch or backup branch of yours remains, the snapshot folder is removed, and database copies are dropped.
