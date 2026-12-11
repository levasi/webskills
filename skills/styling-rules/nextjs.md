# Styling Next.js apps

Use zero-runtime CSS so styles compile to static files that Next.js code-splits per route. The rules in [SKILL.md](SKILL.md) still apply.

## Styling method

- Use CSS Modules (`*.module.css`) for all component and route styles.
- Do not use runtime CSS-in-JS (styled-components, Emotion, etc.). It needs `"use client"`, adds JavaScript bundle weight and injects styles at runtime.
- Do not use inline Tailwind utility classes. If the project already has Tailwind, keep it to `@import "tailwindcss";` in `globals.css`.

## File structure

Two layers: a small global foundation and styles co-located with the components that use them.

```
app/
  globals.css          # resets, CSS variables (tokens), font variables only
  layout.tsx           # imports globals.css, loads fonts with next/font
  dashboard/
    page.tsx
    page.module.css    # route-level styles
components/
  card/
    card.tsx
    card.module.css    # next to the component that uses it
```

## Rules

1. **Keep `globals.css` minimal.** Only resets, CSS variables and font variables. Everything in it is render-blocking and loaded on every route.
2. **Co-locate styles.** Put each `.module.css` next to the component or route that uses it. Next.js code-splits it per route, defers it when the component is loaded with `next/dynamic`, and drops it when the component is deleted.
3. **Theme with CSS custom properties.** Define colors, spacing and dark-mode tokens (`--bg-primary`) in `globals.css`, switching them with `prefers-color-scheme` or a `[data-theme]` attribute. Do not pass theme objects through React Context; that forces client-side re-renders.
4. **Load fonts with `next/font`.** Use `next/font/google` or `next/font/local` in `layout.tsx` and expose each font as a CSS variable. Next.js self-hosts them, avoiding layout shift and external requests.
5. **Keep CSS import order stable.** Turn off ESLint/Prettier import-sorting rules for CSS imports; reordering them changes the cascade in production builds.
6. **Name module classes by the base rules.** No BEM, full class names, no `&-` nesting. Reference them as `styles['card-title']` (or `styles.cardTitle` if the repo already uses camelCase).

## Example

```tsx
// components/card/card.tsx
import styles from './card.module.css';

export function Card({ title }: { title: string }) {
  return (
    <div className={styles.card}>
      <h2 className={styles['card-title']}>{title}</h2>
    </div>
  );
}
```

```css
/* components/card/card.module.css */
.card {
  background: var(--bg-primary);
  padding: var(--space-4);
}

.card-title {
  font-family: var(--font-heading);
}
```
