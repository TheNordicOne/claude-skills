# Project facts

The skill is the same everywhere; the facts are not. Each project keeps its own in `docs/design.md`, so nobody has to ask twice.

## What belongs in it

- **Design sources:** the link to every board, what each covers, the DS link, and which source wins when two disagree.
- **Where code goes:** the shared parts, the app shell, the features, and the selector or class prefixes in use.
- **Running it:** how the app starts, its URL, how to get a signed-in session, and which runs must not overlap with those of other sessions.
- **Git:** the branch work starts from and lands on, whether it uses worktrees or feature branches, how it is integrated, and whether anything is pushed or goes through a pull request.
- **Languages and browsers** the UI supports.
- **Settled design decisions** that no board shows.

Only facts, short. Rules that hold in every project stay in this skill. Never write a secret into it; name the place where it is kept.

## When something is missing

1. Look first: the project's `CLAUDE.md`, README, package scripts, lint config, branches and recent history answer most of it.
2. Ask the owner for the rest in one go, before the work starts. Design links and the git way of working are the usual gaps.
3. Write the answers into `docs/design.md`, and create the file if there is none.

When a fact turns out to be outdated, correct it in the same unit of work.
