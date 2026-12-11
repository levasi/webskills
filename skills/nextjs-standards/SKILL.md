---
name: nextjs-standards
description: >-
  Next.js App Router standards: project structure, Server vs Client Components,
  data fetching, test placement (Vitest + React Testing Library + Playwright),
  styling and performance. Use when building, reviewing, testing or planning
  work in a Next.js app.
---

# Next.js standards

Applies when the repo depends on `next` (check `package.json`). If the repo already follows a different, consistent pattern, keep it and note the deviation.

## Core rules

1. Use the App Router (`app/`) for new routes. Do not add new routes to `pages/` unless the app is still Pages Router only.
2. Components are Server Components by default. Add `"use client"` only to the smallest leaf that needs state, effects, event handlers or browser APIs.
3. Fetch data on the server (Server Components, Server Actions, route handlers), not in client `useEffect`.
4. Use `next/image` for images, `next/font` for fonts and `next/link` for internal links.
5. Give each route segment with async work a `loading.tsx`, and add `error.tsx` where a failure should not take down the whole page.
6. Keep secrets server-only. Only variables prefixed `NEXT_PUBLIC_` reach the browser; never put secrets in them.
7. Use Server Actions for mutations from your own UI; use route handlers (`route.ts`) for endpoints that outside clients call.
8. Match the repo's installed Next.js version; check its docs before using version-specific APIs.

## References

- Folder layout and colocation: [structure.md](structure.md)
- Where tests go and how to run them: [testing.md](testing.md)
- Styling: follow the `styling-rules` skill and its `nextjs.md` (CSS Modules, minimal `globals.css`)
