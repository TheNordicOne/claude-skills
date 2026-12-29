# Reading the design

## Where the design lives

`docs/design.md` lists the sources. Always read the live design; copies in the repo go stale because the owner keeps changing the boards. A new feature may get its own board; ask for the link if it is not listed.

## How to read it

- For claude.ai designs, list the artifact's files first, then read the boards and the canvas file that places them.
- Boards are big. Save them to the scratchpad and pull out labels and markup with a small script instead of reading them whole.
- For every component involved, read its notes and CSS in the DS, not only the boards. The notes hold rules the drawing does not show, such as "every part is optional". Where notes and drawing disagree, say so.

## Snapshot and baseline

- Save the boards and DS files you read into a folder for this unit of work that git ignores locally. Give agents its path.
- That snapshot is the baseline for the whole unit of work, so the scope stays fixed while the owner keeps designing.
- If the owner says the boards moved since, it is a warning to keep using the snapshot, not a request to take up the new design. The owner decides when the next design update is taken up.
- When the owner takes up a DS update, check the whole target against it and fix by root cause, not by one-off patches.

## What the design means

- Screens are designed before their frontend is built. The backend may start earlier; the frontend waits. Don't offer to build it from existing parts or to make mockups instead.
- If a design is missing, say so at once. For a small shared piece, ask whether it needs a design at all. Never wait silently.
- Write a design prompt only when the owner asks for one, and put it in the reply. It states only the new functions and decisions; the designer has the DS at hand.
- Example content on boards is placeholder. Boards the owner made for a feature draw the intended design; don't ask whether to build what they clearly draw.
- Build every DS component, even ones no screen uses yet, and sort each new one into shared or feature code ([building.md](building.md)).
- The DS may be ahead of the code. A component in the DS that the code lacks is wanted, not drift. Tell this to every agent that compares the two.
