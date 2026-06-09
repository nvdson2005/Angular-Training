# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm start          # dev server at http://localhost:4200
npm run build      # production build
npm run watch      # dev build with watch
npm test           # run all tests (vitest)
ng test --include src/app/path/to/file.spec.ts  # single test file
ng generate component features/my-feature       # scaffold component
```

## Architecture

Angular 21 standalone project — no NgModules anywhere. Every component uses `imports: [...]` directly.

**Bootstrap flow:** `src/main.ts` → `bootstrapApplication(App, appConfig)` → `src/app/app.config.ts` (providers) + `src/app/app.routes.ts` (routes) → `src/app/app.ts` (root component with `<router-outlet>`).

**Adding features:** Create a directory under `src/app/` per chapter/concept. Register lazy routes in `app.routes.ts` using `loadComponent` or `loadChildren`.

**Providers:** Add app-wide providers (HTTP, state, etc.) to `appConfig` in `app.config.ts`, not to individual components.

**Testing:** Uses **vitest** (not Karma/Jasmine). Test runner is `@angular/build:unit-test`. Test files follow `*.spec.ts` convention alongside their source files.

**Styles:** SCSS throughout. Global styles in `src/styles.scss`; component styles scoped via `styleUrl` in each component decorator.

**TypeScript:** Strict mode enabled including `strictTemplates`, `strictInjectionParameters`, and `noImplicitReturns`. `module: "preserve"` means ESM imports pass through as-is.
