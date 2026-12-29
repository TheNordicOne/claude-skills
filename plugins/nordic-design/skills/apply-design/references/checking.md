# Checking

## The running app

- Start the app as `docs/design.md` says, from the working copy that holds the unit of work, only while a check needs it. Stop it afterwards. Never restart it for others.
- If a separate working copy needs local secrets, copy the file with its restricted permissions and never print it.
- If the unit of work brings migrations that its target branch does not have, run it against a copy of the development database, never the original. Revert any local line that points at the copy, and drop the copy once the work has landed.
- Don't ask the owner to run commands for you.

## Your own look

- Look after the parts are integrated. Implementer agents do no browser checks.
- Use the owner's signed-in browser through the browser tools, in your own new tab. Never report "needs login" without trying it, and never type passwords.
- Never resize the owner's window, because the owner is using it. Check at the current size; for phone width use a 390px iframe, plus tests and CSS review.
- A leave-page prompt blocks the browser tools. Before a reload, navigation or close, switch off the page's own `beforeunload` handling in your tab. If a tab is stuck anyway, open a new one.
- Compare against the snapshot. For edit modes, compare content positions between the two modes.
- Verify behaviour scenarios such as two tabs, a refresh or a failure yourself, with tests or in the browser. They are not for the owner to try.

## The owner's check

First the final walkthrough ([discussing-differences.md](discussing-differences.md)). Then the owner checks the visible changes, which are not done until they have.

- Ask once all work is finished, with the app running.
- Use AskUserQuestion, one item per question, at most four per call. The owner must always be able to write their own answer, so leave previews out. Next batch after the answers.
- Each question: the exact URL, then one or two short full sentences saying what the owner should now see there. Name the place before using a term. No fragments, no backstory, sizes in rem.
- Verify every URL against the routes or by opening it. Link the exact page, not a search for it.
- Set up special data yourself so the owner sees it as their own signed-in user. Never ask them to sign in as someone else or to build the example.
- For your own visible calls, show a live example and ask about what they see.
- Say things the owner has to do once.
