---
name: apply-design
description: >
  Turns the owner's designs (claude.ai design canvases, a design system artifact, or another design
  source) into code: reading the design, discussing every difference, building in reviewed rounds,
  checking in the browser and keeping the design system in sync. Use when the owner points at a new
  screen or feature design, changed boards or design system components, or a new component to bring
  into a frontend.
argument-hint: "[feature | design change | component]"
license: MIT
metadata:
  author: Alexander Pahn
  version: "1.0"
---

# apply-design

Target: $ARGUMENTS

Turns a design into code. The owner designs on boards and in the design system (DS); the code follows them. The coordinator (you) reads, discusses, dispatches agents and checks. Agents build and review. One target is one unit of work.

**The project's own facts** (design links, where shared parts live, how the app starts, how git is used) are in the project's `docs/design.md`. Read it first. If it is missing or lacks something you need, follow [references/project-facts.md](references/project-facts.md).

## Process

Copy this checklist and tick it off. Go straight from one step to the next: the owner does not review plans and does not want to say "ok" between steps.

```
- [ ] 1. Read docs/design.md, then the live design for the target: boards, DS, and the DS notes of every involved component. Save a snapshot.
- [ ] 2. List every difference between design and code, including features the design quietly added or dropped. Discuss them with the owner.
- [ ] 3. Set up the workspace the way this repo works.
- [ ] 4. Build in rounds: implementer agents with disjoint file sets, each followed by an independent reviewer. Integrate them one by one.
- [ ] 5. Look at the result yourself in the owner's browser.
- [ ] 6. Final walkthrough with the owner: results, your own calls and unclear findings, one item at a time.
- [ ] 7. The owner checks the visible changes.
- [ ] 8. After approval: land the work the way this repo does it, write the decisions into the DS and publish once.
- [ ] 9. Remove every worktree and branch you made.
```

| Step | Read |
|---|---|
| 1 | [references/project-facts.md](references/project-facts.md), [references/reading-the-design.md](references/reading-the-design.md) |
| 2, 6 | [references/discussing-differences.md](references/discussing-differences.md) |
| 3, 4, 8, 9 | [references/agents-and-git.md](references/agents-and-git.md) |
| 4 | [references/building.md](references/building.md), [references/ui-rules.md](references/ui-rules.md), [references/copy.md](references/copy.md) |
| 5, 7 | [references/checking.md](references/checking.md) |
| 8 | [references/ds-sync.md](references/ds-sync.md) |

## Skills and agents

Load the skill when the work touches its area, and name the relevant ones in every agent brief. Skip rows for a stack the project does not use.

| When | Skill or agent |
|---|---|
| Layout, spacing, type, colour, states, focus, motion, consistency | `nordic-design:ui-principles` |
| Reviewing the DS foundations themselves | `nordic-design:design-system-review` |
| Any CSS | `nordic-css:css-authoring`, `nordic-css:css-layout`, `nordic-css:css-features` |
| Shared or duplicated parts | `nordic-core:shared-parts` |
| Angular components and services | `nordic-angular:angular-components`, `nordic-angular:angular-signals`, `nordic-angular:angular-services`, `nordic-angular:eslint` |
| Tests | `nordic-workflow:testing-principles`, `nordic-workflow:tdd`, `nordic-angular:angular-component-tests` |
| Markup, forms, interactive parts | `nordic-web:semantic-html`, `nordic-web:a11y-forms`, `nordic-web:a11y-interactive` |
| UI behaviour, flows, states, labels | `nordic-web:ux-review` |
| TypeScript | `nordic-ts:typescript` |
| Reviewers after each round | `nordic-css:css-reviewer`, `nordic-angular:angular-reviewer`, `nordic-web:a11y-reviewer`, `nordic-web:ux-reviewer`, `nordic-ts:typescript-reviewer`; `nordic-ts:general-reviewer` for anything without its own reviewer |
| DS foundation review, verifying findings | `nordic-design:design-system-reviewer`, `nordic-design:finding-verifier` |

General UI rules live in those skills. The references here name them and add only what they do not cover.

## Red flags

Stop when you catch yourself:

- settling a behaviour difference between design and code with a rule ("the design wins", "old behaviour stays"). The owner decides those;
- asking the owner something the DS, `docs/design.md`, an existing pattern or an earlier decision already answers;
- building a local copy of something a shared part should do. Copies drift;
- widening the unit of work because the boards changed since it started. The snapshot is the baseline;
- publishing the DS before the work is done, or from a copy read earlier. Others edit it too;
- assuming a branch, a branching model or a merge style from another project;
- landing visible work before the owner has looked at it.
