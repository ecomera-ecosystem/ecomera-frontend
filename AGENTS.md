# Ecomera Frontend

## Project context

This repository is an Angular 19.2 / TypeScript 5.7 e-commerce frontend. The app is organized under `src/app`: feature pages/modules, shared components, core services, models, guards, and an authentication interceptor. Current core services include auth, product, category, cart, and order. Angular Material/CDK, RxJS, and Tailwind are dependencies. Environment files are under `src/environments`; scripts and dependencies are defined in `package.json`.

Tests use Jasmine and Karma through Angular CLI. The package scripts provide `npm run build`, `npm test`, `npm run ci:build`, and `npm run ci:test`; there is no package lint script.

## Engineering conventions

- Follow existing Angular module/component/service organization and TypeScript style. Keep components focused and move reusable data access/state behavior into core services.
- Use typed models and the existing RxJS/HTTP patterns. Preserve backend API contracts and environment URL conventions; do not invent backend behavior from UI assumptions.
- Keep authentication/token handling in the existing auth service/interceptor/guard flow. Never log credentials or tokens; avoid storing secrets in source or environment files.
- Use accessible semantic markup, Angular Material/Tailwind conventions already present, and responsive behavior consistent with nearby pages.
- Avoid unnecessary packages and unrelated visual or architectural refactors.

## Testing and workflow

- Use Jasmine/Karma component and service tests following existing `*.spec.ts` files. Cover loading, empty/error states, validation, navigation, and auth outcomes relevant to UI changes.
- Inspect modules, routes, services, models, environments, and tests before changing a feature. Keep changes focused and preserve existing user flows.
- Use `npm ci` for a clean dependency install; run `npm run ci:build` and `npm run ci:test` for CI-style verification. Report actual results; no lint script is defined.
- Do not commit, push, merge, or deploy without explicit authorization.

## Definition of Done

- UI behavior meets acceptance criteria and remains compatible with existing API contracts.
- Relevant unit/component tests cover expected and failure states; build/test results are reported.
- The UI is accessible and responsive according to existing patterns, with no exposed secrets or unrelated changes.
