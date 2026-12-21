---
name: nx-library-structure
description: >
  The folder structure inside a frontend library of an Nx workspace (Angular, React or any other
  framework): topic folders named after their main concept, a fixed set of subfolders, where
  types, helpers, tokens and parts go, and what may leave a topic. Use when creating, moving or
  splitting files in an Nx frontend library, when adding a library, or when reviewing a
  library's layout.
license: MIT
metadata:
  author: Alexander Pahn
  version: "1.0"
---

# nx-library-structure

## Library folder structure

```
<lib>/src/
  index.ts                         # the only export list
  lib/
    <topic>/                       # one per topic, named after its main concept
      <topic>.ts                   # the main concept: component, directive, pipe, hook, service, token, store/slice or function group
      <topic>.html .css            # only if it is a component with its own template and styles
      <topic>.spec.ts
      components/<part>/           # parts of a component topic, flat, one folder each
        <part>.ts .html .css .spec.ts
      directives/<name>.ts         # flat files, no subfolders
      context/<name>.ts            # tokens or contexts this topic reads: a part context or a setting
      constants/<topic>-constants.ts  # constants with a meaning of their own
      types/<topic>-types.ts
      helpers/<name>.ts            # named after its function or the purpose its functions share; else helpers.ts
    shared/                        # same folders, files named after their content; for code several topics use
```

## Rules

- The main concept sits at the top of its topic folder; the fixed folders hold only what belongs to it.
- A component or directive that only exists to compose another one is that one's part (`components/` or
  `directives/`), exported or not; everything else is a main concept.
- A component, directive, pipe or service file holds only that class. A constant it needs is a member of the class;
  a constant with a meaning of its own goes to `constants/`.
- A code constant (like a gap in pixels) of any other file is a `const` in that file.
- Code stays in the topic that uses it, exported or not; code no topic uses stays in the topic whose types it works
  with. Only code several topics of this library use leaves: to `shared/`, or its own topic if the library exports it.
- A pipe (or other template adapter) that only renders a service sits next to that service.
- Types go to `types/`, except types only their declaring helper uses and the interface a token is typed with.
- Otherwise never split a file to fit the folders.
- Specs and their test helpers sit next to the file they test.
- No other folder names, no loose files in `lib/`.
- One component, directive, pipe or service per file.

## Enforced by lint

- Library boundaries: `@nx/enforce-module-boundaries` with `scope:*` and `type:*` tags.
- No loose files in `lib/` and no unknown folder names: `eslint-plugin-boundaries`, `boundaries/no-unknown-files`.
- One class per file: `max-classes-per-file: 1`.

## Sources

- https://nx.dev/docs/kb/folder-structure
- https://angular.dev/style-guide
- https://www.angulararchitects.io/blog/the-perfect-project-setup-for-angular-structure-and-automation-for-more-quality/
