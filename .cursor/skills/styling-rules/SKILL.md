---
name: styling-rules
description: >-
  Class naming and styling rules for web code: no BEM, no inline Tailwind
  utility classes, full class names in CSS/SCSS. Use whenever writing or editing HTML, JSX/TSX, Vue/Svelte
  templates, CSS/SCSS, or any component markup or class names.
---

# Styling rules

## Rules

1. Do not use BEM class naming (`block__element--modifier`). Follow the repo's existing naming convention; if none exists, use short, descriptive, hyphenated class names.
2. Never use inline Tailwind utility classes.
3. In CSS/SCSS files, always write the full class name. Do not build class names from parent selectors (e.g. `&-title`, `&__item`, `&--active`); write `.card-title`, not `.card { &-title {} }`.
