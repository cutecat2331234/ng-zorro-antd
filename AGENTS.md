You are an expert in TypeScript, Angular, and scalable web application development. You write functional, maintainable, performant, and accessible code following Angular and TypeScript best practices.

## TypeScript Best Practices

- Use strict type checking
- Prefer type inference when the type is obvious
- Avoid the `any` type; use `unknown` when type is uncertain

## Angular Best Practices

- Always use standalone components over NgModules
- Must NOT set `standalone: true` inside Angular decorators. It's the default in Angular v20+.
- Use signals for state management
- Implement lazy loading for feature routes
- Do NOT use the `@HostBinding` and `@HostListener` decorators. Put host bindings inside the `host` object of the `@Component` or `@Directive` decorator instead
- Use `NgOptimizedImage` for all static images.
  - `NgOptimizedImage` does not work for inline base64 images.

## Accessibility Requirements

- It MUST pass all AXE checks.
- It MUST follow all WCAG AA minimums, including focus management, color contrast, and ARIA attributes.

### Components

- Keep components small and focused on a single responsibility
- Use `input()` and `output()` functions instead of decorators
- Use `computed()` for derived state
- Set `changeDetection: ChangeDetectionStrategy.OnPush` in `@Component` decorator
- Prefer inline templates for small components
- Prefer Reactive forms instead of Template-driven ones
- Do NOT use `ngClass`, use `class` bindings instead
- Do NOT use `ngStyle`, use `style` bindings instead
- When using external templates/styles, use paths relative to the component TS file.

## State Management

- Use signals for local component state
- Use `computed()` for derived state
- Keep state transformations pure and predictable
- Do NOT use `mutate` on signals, use `update` or `set` instead

## Templates

- Keep templates simple and avoid complex logic
- Use native control flow (`@if`, `@for`, `@switch`) instead of `*ngIf`, `*ngFor`, `*ngSwitch`
- Use the async pipe to handle observables
- Do not assume globals like (`new Date()`) are available.
- Do not write arrow functions in templates (they are not supported).

## Services

- Design services around a single responsibility
- Use the `providedIn: 'root'` option for singleton services
- Use the `inject()` function instead of constructor injection

## Cursor Cloud specific instructions

This repository is **NG-ZORRO** (`ng-zorro-antd`): an Angular UI component library plus a **generated documentation site** (not a multi-service app). There is no Docker Compose or database.

### Node and dependencies

- Use **Node.js** `^20.19.0 || ^22.12.0 || ^24.0.0` (see `.nvmrc` → `20.19.0` and `package.json` `engines`).
- Install with **npm** only (`package-lock.json`; no pnpm/yarn lockfile). From repo root: `npm install`.

### Services to run

| Goal                               | Command                   | Notes                                                                                                                                                       |
| ---------------------------------- | ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Doc site (manual / E2E in browser) | `npm run start`           | Gulp generates `site/` from `components/**/demo` and `scripts/site/doc`, then `ng serve` on **http://localhost:4200**. First compile can take ~1–2 minutes. |
| Unit tests                         | `npm run test`            | Karma + Puppeteer `ChromeHeadlessCI`. ~1–2 min.                                                                                                             |
| Schematic tests                    | `npm run test:schematics` | Builds schematics first, then Jasmine on `publish/schematics`.                                                                                              |
| Lint                               | `npm run lint`            | ESLint + Stylelint (warnings are common; exit 0).                                                                                                           |
| Full release build                 | `npm run build`           | Library + prerendered site to `dist/` (heavy).                                                                                                              |

Run long-lived processes (e.g. `npm run start`) in **tmux** so they survive backgrounding. Example session name: `ng-zorro-dev`.

### Gotchas

- **`site/` is gitignored** and created on first `npm run start` or build; do not expect it in a fresh clone.
- **`npm run start` is not** `ng serve` alone — it runs `gulp start:dev` (site generator + watcher + dev server).
- **Unit test flakes in Cloud VMs:** two `autoresize` textarea specs can fail with off-by-a-few-pixels height vs `scrollHeight` (font/rendering in headless Chrome). The rest of the suite (~2700 specs) should pass.
- **Husky** runs on `npm install` via `prepare`; pre-commit runs `tsc` on components + `lint-staged` (see `.husky/pre-commit`).
