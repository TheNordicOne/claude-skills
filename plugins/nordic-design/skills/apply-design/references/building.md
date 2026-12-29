# Building

Where new code goes and how parts depend on each other. The folders themselves are in `docs/design.md`; how the UI behaves is in [ui-rules.md](ui-rules.md).

## Shared parts

`nordic-core:shared-parts` holds the principle. Applied to a design:

- A gap in a shared part or the app shell is closed in the same unit of work, without asking the owner. A local copy or look-alike is never the answer, because two copies drift and behave differently.
- A feature's own variant of a shared part, doing the same job, is a defect: switch it to the shared part. A genuinely different job may use a different part.
- Share real variants (same purpose, small differences); keep look-alikes with another purpose apart. No master component with a hundred inputs.
- Generic components go into the shared place, components only one feature needs into that feature. Check this every time something is added to the shared place.

## Scaffolding and names

- Scaffold projects and components with the generators the project uses, not by hand.
- Where the framework uses selector prefixes, a new one is short (at most four characters), proposed to the owner and confirmed before use, then enforced by lint. It is never the full product name.

## Boundaries between modules

Where a project is split into modules or features that must stay independent, no module knows anything about another beyond its public contracts.

- Read the project's architecture docs before deciding how modules interact. Don't invent a new interaction pattern.
- Data stays with its owner. A reference to another module's thing is stored by the referencing module; the referenced module stores nothing about who uses it.
- A consumer asks through the contract and uses whatever answers come back. No answer means nothing to show.
- The providing module decides what it supports. The consumer only offers that and passes actions through the contract.

Administration screens belong where the project keeps administration, not in admin sections of the normal app. They need a design too.

## Assets and demos

- Every new icon, font or image has a known licence. If the project declares third-party assets or generates licence notices, update both in the same commit.
- A component with no consumer yet is covered by tests, never by a demo screen in the product.
