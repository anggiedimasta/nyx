# SOTA Vue Stack (2026)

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

## Clean Architecture with SOTA tools

```
src/
├── domain/                    # Pure business logic (no framework deps)
│   ├── entities/              # TypeScript interfaces + Zod schemas
│   ├── repositories/          # Repository interfaces
│   └── validators/            # Zod validation schemas
├── data/                      # Data access (framework-agnostic)
│   ├── api/                   # ofetch API clients
│   ├── persistences/          # localStorage, IndexedDB
│   └── mappers/               # API ↔ domain mappers
├── app/                       # Vue-specific (framework layer)
│   ├── components/            # Vue components (Composition API)
│   ├── composables/           # Vue composables (useXxx)
│   ├── stores/                # Pinia stores
│   ├── router/                # Vue Router config
│   └── views/                 # Page-level components
├── infrastructures/           # DI, config, plugins
└── main.ts                    # Entry point
```

### Key changes from old medusa

| Old (medusa) | New (SOTA) | Benefit |
|--------------|------------|---------|
| Class components (`@Component`) | `<script setup>` + Composition API | Less boilerplate, better TS inference |
| Vuex decorators (`@State`, `@Action`) | Pinia stores (composable-style) | Simpler, no mutations, better TS |
| TSyringe DI | `provide`/`inject` or explicit params | Less magic, easier to test |
| PrimeVue components | shadcn-vue (copy-paste) | Full control, Tailwind-native |
| Webpack + Vue CLI | Vite | 10x faster builds, instant HMR |
| Jest + Vue Test Utils | Vitest + Vue Test Utils | Vite-native, same API, faster |
| ESLint + Prettier | Biome | Single tool, 10x faster |
| Tailwind v2 (PostCSS) | Tailwind v4 (Vite plugin) | CSS-first, no config file |
| Moment.js | date-fns or native Intl | Tree-shakeable |
| Axios | ofetch | Smaller, fetch-based |
| Manual validation | Zod | Type-safe, composable |

### Example: domain entity (SOTA)

```typescript
// domain/entities/Shipment.ts
import { z } from 'zod';

export const ShipmentSchema = z.object({
  sttNumber: z.string().min(1),
  status: z.enum(['BOOKED', 'PICKED_UP', 'IN_TRANSIT', 'DELIVERED', 'CANCELLED']),
  sender: z.string(),
  receiver: z.string(),
  weight: z.number().positive(),
  createdAt: z.string().datetime(),
});

export type Shipment = z.infer<typeof ShipmentSchema>;
```

### Example: Pinia store (SOTA)

```typescript
// app/stores/shipment.ts
import { defineStore } from 'pinia';
import { ref, computed } from 'vue';
import type { Shipment } from '@/domain/entities/Shipment';

export const useShipmentStore = defineStore('shipment', () => {
  const shipments = ref<Shipment[]>([]);
  const loading = ref(false);

  const deliveredCount = computed(() =>
    shipments.value.filter((s) => s.status === 'DELIVERED').length
  );

  async function fetchShipments() {
    loading.value = true;
    try {
      // API call via data layer
      shipments.value = await shipmentApi.getAll();
    } finally {
      loading.value = false;
    }
  }

  return { shipments, loading, deliveredCount, fetchShipments };
});
```

### Example: Vue component (SOTA)

```vue
<!-- app/components/ShipmentCard.vue -->
<script setup lang="ts">
import { computed } from 'vue';
import { useShipmentStore } from '@/app/stores/shipment';
import type { Shipment } from '@/domain/entities/Shipment';

const props = defineProps<{ shipment: Shipment }>();

const store = useShipmentStore();
const isDelivered = computed(() => props.shipment.status === 'DELIVERED');
</script>

<template>
  <div class="rounded-lg border border-border bg-card p-4">
    <h3 class="font-medium">{{ shipment.sttNumber }}</h3>
    <p class="text-sm text-muted-foreground">{{ shipment.sender }} → {{ shipment.receiver }}</p>
    <span v-if="isDelivered" class="text-success text-xs">Delivered</span>
  </div>
</template>
```

## Monorepo structure

For better maintainability, organize as a monorepo with Bun workspaces:

```
medusa-v2/
├── packages/
│   ├── core/              # Pure TS: domain entities, Zod schemas, validators (no Vue deps)
│   │   ├── src/
│   │   │   ├── entities/  # Shipment, STT, Booking, etc.
│   │   │   ├── validators/ # Zod schemas
│   │   │   └── index.ts
│   │   └── package.json
│   ├── ui/                # Shared UI components (shadcn-vue + Tailwind)
│   │   ├── src/
│   │   │   ├── components/ # Button, Card, Input, etc.
│   │   │   ├── composables/ # useToast, useDialog, etc.
│   │   │   └── index.ts
│   │   └── package.json
│   ├── utils/             # Shared utilities
│   │   ├── src/
│   │   │   ├── date.ts    # date-fns wrappers
│   │   │   ├── format.ts  # number/currency formatting
│   │   │   └── index.ts
│   │   └── package.json
│   └── app/               # Main Vue application
│       ├── src/
│       │   ├── app/       # components, stores, router, views
│       │   ├── data/      # API clients, mappers
│       │   └── main.ts
│       └── package.json
├── package.json            # Workspace root
├── biome.json              # Shared lint/format config
├── tsconfig.json           # Shared TS config
└── README.md
```

### Root package.json (workspaces)

```json
{
  "name": "medusa-v2",
  "private": true,
  "type": "module",
  "workspaces": ["packages/*"],
  "scripts": {
    "dev": "bun run --filter @medusa/app dev",
    "build": "bun run --filter @medusa/app build",
    "lint": "biome check .",
    "format": "biome format --write .",
    "typecheck": "bun run --filter '*' typecheck"
  },
  "devDependencies": {
    "@biomejs/biome": "^2.0.0",
    "typescript": "^5.7.0"
  }
}
```

### Package dependencies

```
app → ui, core, utils
ui → (none, peer: vue, tailwindcss)
core → (none, only zod)
utils → (none)
```

### Benefits of monorepo

1. **Shared core** — domain entities and validators used by both app and tests
2. **Shared UI** — components imported by any package, not duplicated
3. **Shared utils** — date formatting, number formatting, etc. in one place
4. **Single lint/format config** — Biome at root applies to all packages
5. **Single TS config** — shared base config, per-package overrides
6. **Atomic commits** — change entity + UI + app in one PR
7. **No publish step** — packages are local, linked via workspaces

### What goes where

| Concern | Package | Example |
|---------|---------|---------|
| Domain entities, Zod schemas | `core` | `Shipment`, `STT`, `Booking` |
| Validation rules | `core` | `ShipmentSchema`, `BookingSchema` |
| Reusable UI components | `ui` | `Button`, `Card`, `DataTable` |
| Shared composables | `ui` | `useToast`, `useDialog`, `usePagination` |
| Date/number formatting | `utils` | `formatDate`, `formatCurrency` |
| API clients, mappers | `app/data` | `shipmentApi`, `shipmentMapper` |
| Pinia stores | `app/stores` | `useShipmentStore` |
| Views, routes | `app` | `ShipmentListView`, `router` |

### Migration from old medusa

1. Start with `core` package — extract domain entities and Zod schemas from old `src/domain/entities/`
2. Then `utils` — extract formatting helpers
3. Then `ui` — create shadcn-vue components as needed (not all at once)
4. Finally `app` — migrate views one module at a time, importing from core/ui/utils

## Migration strategy

1. **Don't rewrite.** Keep existing code working. Add new modules in SOTA style.
2. **Vite first.** Migrate build tooling (highest ROI, zero code changes).
3. **Pinia alongside Vuex.** New stores in Pinia, old stores in Vuex. Migrate one at a time.
4. **New components in SOTA style.** Old components stay until touched.
5. **Dead code removal.** Use `knip` to find unused exports. Delete them.
6. **Standards enforcement.** Biome lint rules on new code. Block PRs that violate.

## What NOT to migrate

- Stable modules that rarely change (leave as-is)
- Feature flags (keep existing system)
- PrimeVue components that work (don't rewrite working UI)
- Webpack config for legacy builds (keep as fallback)
EOF
echo "created"
## Missing pieces for a real migration

### Feature flag strategy (70+ flags)

Medusa uses Unleash/Rox for feature flags. During migration:

1. **Keep the existing flag system working** — don't migrate flags, migrate the code that reads them
2. **New code uses the same flag checks** — `if (isFlagEnabled('flag-booking-v4'))` works the same in Vite
3. **Gradual migration** — flags that control migrated modules can be removed once migration is complete
4. **No new flags in old format** — new features use a simpler flag system (env vars or a lightweight config)

### Testing strategy (500+ tests)

1. **Vitest is Jest-compatible** — most tests will run with minimal changes
2. **Run both test suites in parallel** during migration (Jest for old, Vitest for new)
3. **Migrate tests alongside code** — when a module migrates, its tests migrate too
4. **Don't rewrite tests** — only update imports and config, not test logic
5. **Coverage threshold** — maintain 80%+ coverage during migration (don't let it drop)

### Rollback plan

If migration fails midway:

1. **Vite migration (Phase 1):** Keep webpack config alongside Vite. Switch back by changing package.json scripts.
2. **Pinia migration (Phase 2):** Keep Vuex stores until Pinia migration is verified per store. Stores can coexist.
3. **Architecture migration (Phase 3):** Old modules keep their structure. Only new modules use new structure.
4. **Full rollback:** `git revert` the migration commit. Old code still works.

### CI/CD changes

1. **Build:** `npm run build` → `vite build` (same output, different tool)
2. **Test:** `jest` → `vitest run` (same tests, faster)
3. **Lint:** `eslint` → `biome check` (faster, stricter)
4. **Format:** `prettier` → `biome format` (single tool)
5. **Type check:** `tsc --noEmit` (same, just faster with Vite)

### i18n migration

- vue-i18n 8 → 9: Composition API support, better TS
- Locale files: JSON → same format, no changes needed
- Translation keys: same, no changes needed
- Only the setup code changes (createI18n vs new VueI18n)

### Performance benchmarks (before/after)

| Metric | Before (webpack) | Target (Vite) |
|--------|-----------------|---------------|
| Dev build | ~30s | < 5s |
| HMR | ~2s | < 100ms |
| Production build | ~3min | < 1min |
| Test run | ~2min | < 30s |
| Bundle size | ~2MB | < 1.5MB (tree-shaking) |

### Deployment strategy

1. **Blue-green deployment** — run old and new versions side by side
2. **Feature flag gating** — use existing flags to control which version serves which users
3. **Gradual rollout** — 5% → 25% → 50% → 100% traffic to new version
4. **Rollback** — switch traffic back to old version if issues detected
5. **Monitoring** — error rate, latency, user complaints during rollout

### Team onboarding

1. **README** — setup instructions (bun install, bun dev, bun test)
2. **Architecture doc** — Clean Architecture layers, what goes where
3. **Code examples** — 3-5 examples of common patterns (component, store, API call)
4. **Lint rules** — Biome config with explanations
5. **PR template** — checklist for new code (standards, tests, types)

### What's still NOT covered (out of scope for docs)

- Actual code migration (that's implementation, not planning)
- Performance profiling (needs real data from production)
- User acceptance testing (needs real users)
- Infrastructure changes (Kubernetes, CDN, etc.)

## Component architecture

### Merge similar components

Merge when they share 80%+ of their API and behavior. Don't merge when fundamentally different.

| Merge | Reason |
|-------|--------|
| Button + IconButton | Same component, icon is a slot |
| Dialog + ConfirmDialog | ConfirmDialog = Dialog + 2 buttons (preset) |
| Toast + Notification | Same thing, different name |
| Dropdown + Select + Combobox | Same component, `searchable` prop toggles filter |
| Card + Panel | Same visual, pick Card |

### Don't add prop bloat — use composition

```vue
<!-- ❌ Bad: 20 props -->
<Button label="Save" icon="check" severity="danger" loading badge="3" tooltip="Save" />

<!-- ✅ Good: composition -->
<Button variant="destructive" :disabled="loading">
  <Loader2 v-if="loading" class="animate-spin" />
  <CheckIcon v-else />
  Save
  <Badge v-if="count" variant="destructive">{{ count }}</Badge>
</Button>
```

Rule: if a prop only changes visual appearance, use Tailwind classes or variants. If it changes behavior, keep it as a prop.

### Versioning

- **Monorepo (local packages):** No versioning. Packages linked via workspaces. Changes are atomic (one PR).
- **Published npm package:** Semantic versioning (major.minor.patch). Only if multiple projects consume it.
- **shadcn-vue style (copy-paste):** No versioning. You own the code.

Recommendation for medusa-v2: monorepo with workspaces. No versioning.

### Local → global promotion

**Promote to `packages/ui/` when:**
- Used in 3+ places
- No page-specific logic
- Consistent API (props, events)
- Has tests

**Keep local in `packages/app/` when:**
- Used in 1-2 places
- Has page-specific logic
- One-off layout

**Promotion process:**
1. Component created in `app/components/` (local)
2. When used in 3+ places → move to `ui/components/` (global)
3. Add to `ui/index.ts` exports
4. Add tests in `ui/__tests__/`

Anti-pattern: Don't pre-promote. Wait until the third usage. Premature abstraction is worse than duplication.
