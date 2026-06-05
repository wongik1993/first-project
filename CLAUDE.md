# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm start          # Dev server at http://localhost:4200 (auto-reloads on file changes)
npm run build      # Production build → dist/
npm run watch      # Dev build with watch mode
npm test           # Run unit tests with Vitest via Angular CLI
```

Scaffold new Angular artifacts with the CLI:
```bash
ng generate component <name>   # creates component with .scss, .html, .ts, .spec.ts
ng generate --help             # list all available schematics
```

## Architecture

Angular 21 standalone application (no NgModules). Entry point is `src/main.ts` → bootstraps `App` from `src/app/app.ts` using `appConfig` (`src/app/app.config.ts`).

- **Standalone components** — all components use `imports: [...]` directly; there are no shared NgModules.
- **Routing** — `provideRouter(routes)` is configured in `appConfig`; routes are defined in `src/app/app.routes.ts`. The root component renders `<router-outlet>`.
- **State** — Angular signals (`signal()`) are used for reactive state rather than RxJS subjects where possible.
- **Styles** — SCSS throughout; global styles in `src/styles.scss`, component-scoped styles co-located as `.scss` files.
- **Tests** — Vitest with Angular's `TestBed`; spec files sit next to the source files they test (`.spec.ts`).

## Component Conventions

- Use `input()` and `output()` functions instead of decorators
- Set `changeDetection: ChangeDetectionStrategy.OnPush`
- Use native control flow (`@if`, `@for`) instead of `*ngIf`, `*ngFor`

## Code Style

Prettier is configured (`.prettierrc`): 100-char print width, single quotes, Angular HTML parser for `.html` files. TypeScript strict mode is fully enabled including `strictTemplates` and `strictInjectionParameters`.
