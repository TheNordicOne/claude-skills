---
name: angular-services
description: Angular service design, dependency injection, and providedIn strategy. Activate when editing `.service.ts` files or any `@Injectable()` class — covers DI patterns and singleton evaluation.
license: MIT
compatibility: Requires Angular 20+
---

# Angular Services

## Service Design

- Single responsibility per service
- Use `inject()` function — never constructor injection
- Implement lazy loading for feature routes
- Time comes from one injected clock service (root-provided, in the shared kit): components and services never call `Date.now()` or `new Date()` without a value; tests provide a fake clock

## `providedIn` Strategy

**Do NOT default to `providedIn: 'root'`.** For every service, ask: _"Can this truly be a singleton?"_

- **`providedIn: 'root'`** — only for genuine singletons (app-wide state, HTTP clients, auth)
- **Component-level** — when the service is tied to a component's lifecycle
- **Route-level** — when the service should exist only within a feature route
- **No `providedIn`** — when the service needs explicit provisioning by a parent

If in doubt, start without `providedIn` and provide it at the narrowest scope that works.

## Fields

A service follows the same field rules as a component: see `nordic-angular:angular-components`, "Fields of a class Angular creates".
