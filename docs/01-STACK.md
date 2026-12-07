# SOTA Stack

## Build & Tooling

| Tool | Version | Replaces | Why |
|------|---------|----------|-----|
| **Vite** | 6+ (Rolldown) | Vue CLI (webpack) | 10x faster builds, native ESM, instant HMR |
| **Bun** | 1.2+ | npm/yarn/pnpm | Faster install, built-in test runner, TypeScript support |
| **Biome** | 2.x | ESLint + Prettier | Single tool, 10x faster, zero config conflicts |
| **TypeScript** | 5.7+ | 4.x | Better inference, stricter checks, faster compile |

## Framework

| Tool | Version | Replaces | Why |
|------|---------|----------|-----|
| **Vue** | 3.5+ (Vapor mode) | Vue 3.0 + class components | Composition API, `<script setup>`, Vapor (no VDOM) |
| **Vue Router** | 4.x | Vue Router 3 | Composition API, better TS support |
| **Pinia** | 3.x | Vuex 4 | Simpler API, better TS, no mutations |
| **vue-i18n** | 9+ | vue-i18n 8 | Composition API support |

## Styling

| Tool | Version | Replaces | Why |
|------|---------|----------|-----|
| **Tailwind CSS** | 4.x | Tailwind v2.2.17 | CSS-first config, no PostCSS, 5x faster |
| **shadcn-vue** | latest | PrimeVue | Copy-paste components, full control, Tailwind-native |
| **Lucide** | latest | Font Awesome / custom | Tree-shakeable, modern icons |

## Testing

| Tool | Version | Replaces | Why |
|------|---------|----------|-----|
| **Vitest** | 3.x | Jest | Vite-native, 10x faster, same API |
| **Vue Test Utils** | 2.x | Vue Test Utils 1 | Vue 3 support |
| **Playwright** | latest | Cypress | Faster, multi-browser, better DX |

## Utilities

| Tool | Version | Replaces | Why |
|------|---------|----------|-----|
| **Zod** | 3.x | Manual validation | Type-safe runtime validation |
| **ofetch** | latest | Axios | Smaller, fetch-based, auto-retry |
| **date-fns** | 4.x | moment.js | Tree-shakeable, immutable |
| **VueUse** | latest | Custom composables | 200+ battle-tested composables |

## What NOT to use (deprecated)

| Avoid | Use instead | Reason |
|-------|-------------|--------|
| Vue CLI (webpack) | Vite | 10x faster builds |
| Vuex 4 | Pinia 3 | Simpler, better TS |
| Class components | Composition API + `<script setup>` | Modern, less boilerplate |
| ESLint + Prettier | Biome 2.x | Single tool, faster |
| Tailwind v2 | Tailwind v4 | CSS-first, no PostCSS |
| Moment.js | date-fns or native Intl | Tree-shakeable |
| Axios | ofetch or native fetch | Smaller bundle |
| TSyringe (DI) | provide/inject or explicit params | Simpler, less magic |
| Jest | Vitest | Vite-native, faster |
| PrimeVue (if redesigning) | shadcn-vue | Full control, Tailwind-native |

## Biome configuration

```json
{
  "$schema": "https://biomejs.dev/schemas/2.6.10/schema.json",
  "linter": { "enabled": true, "rules": { "recommended": true } },
  "formatter": {
    "enabled": true,
    "indentStyle": "space",
    "indentWidth": 2,
    "lineWidth": 100
  },
  "javascript": { "formatter": { "quoteStyle": "single", "semicolons": "always" } },
  "files": { "includes": ["**", "!**/node_modules", "!**/dist", "!**/coverage"] }
}
```

One command replaces ESLint + Prettier:
```bash
bun run biome check --write .   # lint + format in one pass
```

## Vite configuration

```typescript
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
  plugins: [vue(), tailwindcss()],
  resolve: {
    alias: { '@': '/src' },
  },
  build: {
    target: 'es2024',
    sourcemap: true,
  },
});
```

No PostCSS config needed — Tailwind v4 is a Vite plugin.

## Tailwind v4 (CSS-first)

```css
/* src/style.css */
@import "tailwindcss";

@theme {
  --color-primary: oklch(0.577 0.245 27.325);
  --color-primary-foreground: oklch(0.971 0.013 17.38);
  --font-sans: "Geist Variable", sans-serif;
  --radius: 0.625rem;
}
```

No `tailwind.config.js` needed. Everything is in CSS.
EOF
echo "created 01-STACK.md"