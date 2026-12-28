---
name: angular-feature
description: Implement or extend an Angular 19 frontend feature involving components, routing, core services, forms, or API-backed state.
---

# Angular feature workflow

1. Trace the feature through routes/modules, page and shared components, core services, models, guards/interceptors, and existing Jasmine tests.
2. Preserve the established Angular module and RxJS patterns. Define typed API data from the existing service/model contract; do not infer backend behavior without evidence.
3. Keep components focused, handle loading/empty/error states, and preserve auth/interceptor behavior. Do not log credentials or tokens.
4. Follow existing accessibility, responsive, Material/Tailwind, and form-validation patterns.
5. Add/update Jasmine/Karma tests for success and failure states. Run `npm run ci:build` and `npm run ci:test`; report actual browser/tooling limitations.
