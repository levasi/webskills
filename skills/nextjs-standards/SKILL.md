---
name: nextjs-standards
description: >-
  Team conventions for Next.js App Router apps: project structure, Server vs
  Client Components, data fetching, test placement (Vitest + React Testing
  Library + Playwright), styling, and how agency roles apply them. Use when
  building, reviewing, testing or planning work in a Next.js app.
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
8. In Next.js 15+, `params`, `searchParams`, `cookies()` and `headers()` are async; await them.
9. Pass only serializable props from Server to Client Components: no functions (except Server Actions) and no class instances.
10. Match the repo's installed Next.js version; check its docs before using version-specific APIs.
11. In new apps, Google sign-in opens in a popup, not a full-page redirect (e.g. Firebase `signInWithPopup`, Google Identity Services `ux_mode: "popup"`; with Auth.js, open the sign-in route in a popup window and close it on callback). Open the popup straight from the click handler so browsers don't block it, and fall back to redirect only when the popup is blocked. Existing apps keep their current flow unless asked to change it.

## References

- Folder layout and colocation: [structure.md](structure.md)
- Where tests go and how to run them: [testing.md](testing.md)
- Styling: follow the `styling-rules` skill and its `nextjs.md` (CSS Modules, minimal `globals.css`)

## Deeper API guidance

These standards cover team conventions. For framework API correctness (RSC boundaries, async request APIs, caching directives, metadata, hydration errors, parallel routes), use the `nextjs` skill from Vercel's plugin if it is installed, or the official docs at https://nextjs.org/docs.

When they disagree: the docs win on API usage; these standards win on conventions (structure, tests, styling).
