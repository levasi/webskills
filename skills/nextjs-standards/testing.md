# Testing Next.js apps

Stack: **Vitest + React Testing Library** for unit and component tests, **Playwright** for end-to-end tests. If the repo already uses another runner (e.g. Jest), keep it and apply the same placement rules.

## Where tests go

```
components/card/
  card.tsx
  card.test.tsx          # component test next to the component
lib/
  format.ts
  format.test.ts         # unit test next to the function
app/dashboard/
  page.tsx
  _components/
    stats-panel.tsx
    stats-panel.test.tsx # tests are safe inside app/ (not routable)
e2e/
  checkout.spec.ts       # Playwright flows, one file per user journey
  fixtures/
vitest.config.mts
vitest.setup.ts          # e.g. @testing-library/jest-dom matchers
playwright.config.ts
```

## Rules

1. **Colocate unit and component tests** next to the file they test, named `<file>.test.ts(x)`.
2. **Never put test files in `pages/`.** The Pages Router turns every file there into a route.
3. **Put E2E tests in a root `e2e/` folder**, named `<journey>.spec.ts`, so Vitest and Playwright never pick up each other's files. Exclude `e2e/**` in `vitest.config.mts`.
4. **Test async Server Components with Playwright.** Vitest cannot render async Server Components. Move their logic into `lib/` functions and unit-test those.
5. **Server Actions and route handlers:** unit-test the `lib/` functions they call; cover the request wiring with an E2E test.
6. **Client Components:** test with React Testing Library by behavior (roles, labels, text), not class names or implementation details.
7. **Every P0 acceptance criterion** needs at least one test: a Vitest test for logic and components, a Playwright test for full user flows.

## Commands

```bash
npx vitest            # watch mode
npx vitest run        # CI
npx playwright test   # E2E (set webServer in playwright.config.ts to start the app)
```

Prefer the repo's `package.json` scripts (`npm test`, `npm run test:e2e`) when they exist.
