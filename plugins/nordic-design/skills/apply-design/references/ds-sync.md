# Syncing the design system

The DS stays in sync with the owner's decisions. Updating it is your job; don't ask whether to.

- **What to write.** When a decision changes how a DS component or rule behaves, update that component's notes, and its CSS where needed. Write rules as rules, not as the one case that exposed them.
- **When.** Keep the changed files locally during the unit of work and publish once, after the owner's approval. Published artifacts have a daily limit, so never publish per fix.
- **Re-read first.** Right before the publish, read each file you changed again, apply your edit to that fresh copy, and publish only those files. Other agents and the owner edit the DS too, and publishing an older copy silently overwrites their work.
- **Tell the owner** in one line that the DS was updated.

A project without a DS skips this step. Its decisions go into `docs/design.md`.
