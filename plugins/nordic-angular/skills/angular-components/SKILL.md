---
name: angular-components
description: Angular v20+ component architecture. Activate when editing `.component.ts`, `.directive.ts`, or Angular inline/external templates — covers standalone components, bindings, control flow, and class structure.
license: MIT
compatibility: Requires Angular 20+ and TypeScript 5+
---

# Angular Components

Rules for Angular v20+ component development. For signals see angular-signals, for services see angular-services.

## Component Architecture

- **Standalone components only** — never use NgModules
- **Do NOT set `standalone: true`** — it's the default in v20+
- `ChangeDetectionStrategy.OnPush` in every `@Component` decorator
- Prefer inline templates for small components
- Forms: prefer Signal Forms (`@angular/forms/signals`), then Reactive, then Template-driven
- Keep components small and focused on a single responsibility
- Reusing, extending or splitting shared components follows `nordic-core:shared-parts`

## Inputs, Outputs & Queries

- **Use `input()` and `output()` functions** — never `@Input`/`@Output` decorators
- Use `computed()` for derived state from inputs

## Host Bindings

- **DO NOT use `@HostBinding`/`@HostListener`** — put bindings in the `host` object of the decorator
- Use `NgOptimizedImage` for all static images (does not work for inline base64)

## Selectors

- Each module or library uses its own prefix of at most 4 characters that identifies its origin (kebab-case for components, camelCase for directives)

## Fields of a class Angular creates

Applies to components, directives, pipes and services.

- A field is one of four things: an injection (`inject(…)`), a signal (`signal`, `computed`, `input`, `linkedSignal`,
  resources and the like), a function, or an Observable for events (a `Subject`).
- All state is a `signal(…)`, even if it does not change yet. That includes every `Map`, `Set`, array or object held
  in a field. Inside a function, a `Map` or `Set` stays plain.
- A value derived from other signals is a `computed(…)`. A value that depends on no signal is a plain `signal(…)`:
  a `computed` that reads no signal is refused (`@angular-eslint/reactive-context-must-read-signal`).
- Constants are never plain fields: a constant with meaning goes to the topic's `constants/`, a code constant is a
  `signal(…)` member.
- No static fields. Static methods, such as Angular's `ngTemplateContextGuard`, are functions and stay.
- Order: injections first, then everything else. This means plain `inject(…)` calls. An inject helper that needs
  other members (`injectRetry(this.state, this.errorState)`) sits below them and gets them as plain values; never
  turn its arguments into getters only to move it up.

```ts
@Service()
export class MosText {
  private readonly locale = inject(LOCALE);

  private readonly texts = signal(flatten(inject(MOS_WORDING)));
  private readonly plurals = signal(new Intl.PluralRules(WORDING_LANGUAGE)); // WORDING_LANGUAGE from constants/
}
```

## Member Visibility

- `protected` — members accessed from the template only
- `private` — internal members not used in the template
- `readonly` — properties initialized by Angular (inputs, queries)

## Bindings

- **DO NOT use `ngClass`** — use `[class.name]` bindings
- **DO NOT use `ngStyle`** — use `[style.prop]` bindings
- **No property binding for static strings** — `mode="pagination"` not `[mode]="'pagination'"`
- Self-closing tags for components and elements without content

## Templates

- **Native control flow only** — `@if`, `@for` (with `track`), `@switch` — never `*ngIf`, `*ngFor`, `*ngSwitch`
- Use the async pipe for observables
- No arrow functions in templates (not supported)
- No global access (e.g., `new Date()`) in templates
- Keep templates simple — extract complex logic into component methods

## Event Handlers

- Name handlers for the **action** they perform, not the triggering event
- **Never start handler names with "handle"** — use `saveUser()` or `onSave()`, not `handleClick()`
- Keep lifecycle hooks simple; delegate complex logic to well-named helper methods

## Template comments
Hard rule: a template comment only says what the markup cannot (why, a constraint). Never narrate the markup (see the typescript skill's Comments area).
