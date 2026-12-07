# Architecture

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
| Axios | ofetch or native fetch | Smaller bundle |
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
│   ├── ui/                # Shared UI components (shadcn-vue + Tailwind)
│   ├── utils/             # Shared utilities (date, format, etc.)
│   └── app/               # Main Vue application
├── package.json           # Workspace root
├── biome.json             # Shared lint/format config
└── tsconfig.json          # Shared TS config
```

### Package dependencies

```
app → ui, core, utils
ui → (none, peer: vue, tailwindcss)
core → (none, only zod)
utils → (none)
```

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

### Benefits of monorepo

1. **Shared core** — domain entities and validators used by both app and tests
2. **Shared UI** — components imported by any package, not duplicated
3. **Shared utils** — date formatting, number formatting, etc. in one place
4. **Single lint/format config** — Biome at root applies to all packages
5. **Single TS config** — shared base config, per-package overrides
6. **Atomic commits** — change entity + UI + app in one PR
7. **No publish step** — packages are local, linked via workspaces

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
<!-- Bad: 20 props -->
<Button label="Save" icon="check" severity="danger" loading badge="3" tooltip="Save" />

<!-- Good: composition -->
<Button variant="destructive" :disabled="loading">
  <Loader2 v-if="loading" class="animate-spin" />
  <CheckIcon v-else />
  Save
  <Badge v-if="count" variant="destructive">{{ count }}</Badge>
</Button>
```

Rule: if a prop only changes visual appearance, use Tailwind classes or variants. If it changes behavior, keep it as a prop.

### Versioning

- **Monorepo (local packages):** No versioning. Packages linked via workspaces. Changes are atomic.
- **Published npm package:** Semantic versioning. Only if multiple projects consume it.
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
EOF
echo "created 02-ARCHITECTURE.md"