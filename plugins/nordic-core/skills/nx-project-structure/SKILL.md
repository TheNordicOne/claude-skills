---
name: nx-project-structure
description: >
  The folder structure inside frontend libraries and apps of an Nx workspace (Angular, React or
  any other framework): topic folders named after their main concept, one folder per kind of
  building block, where constants, types, helpers and parts go, how an app splits into core,
  features and screens, file names, and the order of declarations inside a file. Use when
  creating, moving or splitting files in an Nx frontend library or app, when adding one, or when
  reviewing a project's layout.
license: MIT
metadata:
  author: Alexander Pahn
  version: "2.0"
---

# nx-project-structure

## Library folder structure

```
<lib>/
  <export file>                    # the library's only export list (index.ts, or the framework's equivalent)
  <topic>/                         # one per topic, named after its main concept
    <main concept>                 # its file with its template, styles and tests, on top
    <kind>/<name>                  # one folder per kind of building block, named as the framework names it
                                   # (components, directives, pipes, services, injection tokens, hooks ...); each
                                   # entry is a file, or a folder if it needs more than one
    constants/<topic>-constants    # constants with business meaning (labels, icons, limits, route paths)
                                   # (in shared/: shared-constants)
    types/<topic>-types            # its types, in one file (in shared/: shared-types)
    helpers/<purpose>              # one file per purpose, named after it (money-format: formatAmount, formatCurrency);
                                   # functions without a shared purpose go together into `helpers`
  shared/                          # same folders, for what several topics use
```

In an Nx library `<lib>` is `src/lib/` and the export file is `src/index.ts`, because Nx lays libraries out that way.

Rules:

- The main concept sits on top of its topic; everything else goes into the topic's folders. No other folders, no
  loose files.
- A building block that only exists to make up another one is that one's part, exported or not; everything else
  is a main concept.
- A building block's file holds only that block: code constants (sizes, counts, timings only its code needs) are its
  members (in Angular as signals, see `nordic-angular:angular-components`, "Fields of a class Angular creates"),
  constants with business meaning go to `constants/`, types to `types/`, functions to `helpers/`.
- Code stays in the topic that uses it, exported or not. Code several topics use goes to `shared/`.
- Tests sit next to what they test.
- Where the framework requires a layout, conventions or the casing of folder and file names, it wins.

## App folder structure

```
<app>/
  <entry and root files>           # as the framework lays them out
  core/                            # what the app itself uses exactly once, in kind folders as the framework names
                                   # them, plus constants/, types/ and helpers/
  <feature>/                       # one per feature; deleting it removes the feature
    <screen>/                      # one per screen, built like a library topic
    shared/                        # what several screens use, in the topic's folders
  shared/                          # what several features use, in the topic's folders
```

Rules:

- A feature with one screen is that screen.
- Folder names drop the feature's prefix; file names follow the framework's convention.
- Code several screens use goes to the feature's `shared/`, code several features use to the app's `shared/`, code
  several apps use into a library.
- Where the framework requires a layout (e.g. file-based routing such as Next.js `app/`), it wins; a template's
  default folders (e.g. MVC's `Controllers/` and `Views/`) are not required.

## File names (Angular CLI 2025 style)

| Kind | File |
| --- | --- |
| Component, service, directive | `user-profile.ts` |
| Interceptor, guard, resolver | `auth-interceptor.ts`, `auth-guard.ts` |
| Spec | `auth-interceptor.spec.ts`, next to the file |

The dot style (`auth.interceptor.ts`) is the 2016 style.

## Order inside a file

1. imports
2. interfaces and types
3. consts
4. functions and classes

A const that needs a class while the module loads is a design smell: make it a function.

```ts
// wrong: Page is used before its declaration
const ROUTES: Routes = [{ path: '', component: Page }];

// right
function routes(): Routes {
  return [{ path: '', component: Page }];
}
```

## Enforced by lint

- Project boundaries: `@nx/enforce-module-boundaries` with `scope:*` and `type:*` tags.
- No loose files and no unknown folder names: `eslint-plugin-boundaries`, `boundaries/no-unknown-files`.
- File order: a local rule `declaration-order` (imports, then interfaces and types, then consts, then functions and
  classes).
- Fields of a class Angular creates: a local rule `component-fields`.

## Sources

- https://angular.dev/style-guide
- https://nx.dev/docs/kb/folder-structure
- https://learn.microsoft.com/dotnet/architecture/modern-web-apps-azure/develop-asp-net-core-mvc-apps#structuring-the-application
- https://www.angulararchitects.io/blog/the-perfect-project-setup-for-angular-structure-and-automation-for-more-quality/
- https://github.com/angular/angular-cli/blob/main/packages/schematics/angular/interceptor/schema.json
