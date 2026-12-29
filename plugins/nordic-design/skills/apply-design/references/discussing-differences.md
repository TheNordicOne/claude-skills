# Discussing differences

## Make the list

Compare the snapshot with the code, the docs and earlier decisions. List every difference, with a "feature changes" part for behaviour the design quietly added, dropped or changed. Old features a redesign drops count too.

## What goes to the owner

- Every behaviour difference between design and code. No rule settles it: not "the design wins", not "the old behaviour stays". The owner decides what the product does, and a rule applied silently hides that a choice was made.
- A DS note that avoids a native element where the native one would do. Raise it; don't follow it silently.
- Agents that find a behaviour difference hold it and report it to you. They never settle it.

## What you decide yourself

You may decide these so work doesn't stall, but each decision is still presented for review: list it in the final walkthrough with its reason, and the owner keeps or changes it.

- Changes the DS makes to an existing component: adopt all of them, except the native-element case above. Code and design stay in sync.
- Conflicts between a board and the DS: the order in `docs/design.md` decides, otherwise the DS notes.
- A UI convention the design contradicts itself on, such as button order: follow the common pattern people know.
- Undrawn states, gaps in shared parts, and cases equivalent to one already decided.
- Technical structure with no visible effect.

## How to discuss

- Design differences go to the owner as AskUserQuestion items, up to four per call, each self-contained: what the design shows, what the code does, the options.
- Offer the real options, "leave it as it is" included. A set that only holds the answers you like is steering.
- An owner answer starts a discussion; it is not a verdict. Respond to it, and show the next item only when the owner says to move on.
- When a difference points at a rule, in the DS or the code, discuss the rule and not only the spot that exposed it.
- Plain words: what the person sees, the problem, the options. No ruling numbers, sizes or values.
- An answer of "??" means the owner did not understand. Rephrase; never treat it as approval.
- When the owner pushes back on something already built, say what you would change and wait for their OK.
- A "why" question is a question, not an order. Answer it in a line or two and change nothing until asked.

Once the differences are settled, build. The owner does not review plans, and you do not wait for an "ok" between steps.

## Review findings

- Never apply a finding blindly, and never send findings to the owner one by one for approval.
- For each finding, check the claim and look for a reason the code differs on purpose: docs, history, comments, decisions.
- Clear and safe: the implementer or a `nordic-design:finding-verifier` agent fixes it, and a reviewer checks the fix again.
- Unclear: keep it for the final walkthrough.
- Ignore findings that only affect Apple devices or Safari, unless `docs/design.md` names them as supported.
- Reviews measure against all UI and UX principles, not a chosen few.

## Final walkthrough

While agents run, give the owner no interim reports. Keep notes next to the snapshot, uncommitted. When all work is done, walk the owner through the results, your own calls and the unclear findings: one item at a time as formatted markdown, short, each with a verified URL to check it and just enough context. Leave sizes and values out of what the owner should check.
