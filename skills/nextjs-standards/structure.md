# Next.js project structure

```
app/
  layout.tsx             # root layout: globals.css, fonts, providers
  globals.css
  (marketing)/           # route group: shares a layout, not part of the URL
    page.tsx
  dashboard/
    layout.tsx
    page.tsx
    page.module.css
    loading.tsx
    error.tsx
    _components/         # private folder: never routable, used only by this route
      stats-panel.tsx
  api/
    webhooks/route.ts    # route handler for external callers
components/              # UI shared across routes
  card/
    card.tsx
    card.module.css
    card.test.tsx
lib/                     # server and shared logic, data access, utilities
  format.ts
  format.test.ts
e2e/                     # Playwright end-to-end tests
public/                  # static files served from /
```

## Rules

1. **Colocate by use.** Code used by one route lives in that route's `_components/` (or `_lib/`) folder. Move it to `components/` or `lib/` only when a second route needs it.
2. **Only special files are routable.** In `app/`, only `page`, `route`, `layout`, `loading`, `error`, `not-found` and similar special files affect routing, so components, styles and tests can sit next to them safely.
3. **Prefix private folders with `_`** to make the intent explicit and keep them out of routing.
4. **Use route groups `(name)`** to share layouts or split sections without changing URLs.
5. **Keep business logic in `lib/`** as plain functions. Pages, Server Actions and route handlers call into it, which keeps it easy to unit-test.
6. **Mark server-only modules** with `import 'server-only'` when they touch secrets or the database.
7. If the repo uses a `src/` folder, put `app/`, `components/` and `lib/` inside it; keep `public/`, `e2e/` and config files at the root.
