# UI rules

These hold in every project. Read each one for its reason: they are intent, not bans. When a rule would change what a board or an owner decision says, or two rules pull apart, flag it to the owner instead of applying it silently.

## Text size

Main text (rows, fields, labels, helper and error text, tooltips, what a library renders by default) never goes below 1rem. Smaller steps exist for their purpose, such as secondary labels in dense lines, so this is no literal floor for every text. Tell every implementer and reviewer.

## Behaviour

- **Only explicit actions change things.** Forms and filters apply only on their save or apply button; cancel, Esc and clicking outside leave everything unchanged. A picked item is added only by its add button. Never add a half-made choice on save.
- **No arbitrary limits.** No maximum length or count the owner did not ask for. Constraints with a real reason, such as a single line or a valid format, are fine.
- **Edit modes draw the exact layout.** An edit or arrange mode shows every item at the same position and size as the normal view. Edit controls lie on top and take no layout space, and tests assert the same content box in both modes. A board that draws edit mode with extra padding is drift: flag it.
- **Configure in one place.** What has a settings dialog is configured there, the order of its items included, not by dragging in the view.
- **View transitions only between top-level areas** of the app. Never inside an area: not for folders, routes, parameters, queries or paging. The decision lives in one shared place, and nothing jumps while content loads.

## Rules other skills hold

- **Native elements first** (`nordic-web:semantic-html`): a dialog is the browser's `<dialog>`, never a hand-rolled overlay.
- **Fixed parts never hide** (`nordic-design:ui-principles`, layout): the exception is a board that explicitly draws something hidden. Secondary information may hide when empty. Check sparse data in briefs and reviews: no text, no fields, an empty folder, one page.
- **Disable rarely** (`nordic-web:ux-review`): empty lists keep search, sort and filter fully usable.
- **Undrawn states** (`nordic-web:ux-review`): use the shared state components and existing copy. A missing state component is built as a shared part.
- **Consistency** (`nordic-design:ui-principles`): a behaviour the owner decides for one case applies to every equivalent case without asking.

## Empty places and URLs

- **Empty replaces content.** An empty place shows its empty state in place of its content, never a note above empty cards. Fixed controls such as search, filters and actions stay.
- **Clean URLs.** No technical parts in paths people see. If a URL's shape is not obvious, ask the owner.
