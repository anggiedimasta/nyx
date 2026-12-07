# Medusa Migration Plan: Vue CLI → SOTA Vue

## Current State

- **Framework:** Vue 3.5 + Vuex 4 + Vue CLI (webpack)
- **UI:** PrimeVue + Tailwind CSS v2.2.17 (PostCSS 7 compat)
- **State:** Vuex with TypeScript decorators
- **DI:** TSyringe
- **Testing:** Jest + Vue Test Utils
- **Scale:** 4,692 source files, 149 entities, 141 controllers, 1,150+ components, 500+ tests, 70+ feature flags
- **Build:** webpack 4/5 via Vue CLI, Module Federation, Sentry, Moment locales

## Target State (SOTA)

- **Build:** Vite 6+ (ESBuild/Rolldown)
- **Framework:** Vue 3.5 (Composition API, `<script setup>`, Vapor mode)
- **State:** Pinia 3
- **UI:** Tailwind CSS v4 (CSS-first config)
- **Testing:** Vitest + Vue Test Utils
- **TypeScript:** 5.7+, strict mode

## Migration Phases

### Phase 1: Build tooling (Vite migration) — 2-3 weeks

**Goal:** Replace Vue CLI (webpack) with Vite. No code changes. Just build config.

**Steps:**
1. Install Vite + @vitejs/plugin-vue
2. Create vite.config.ts with path aliases matching tsconfig
3. Migrate environment variables (Dotenv → Vite env)
4. Migrate Moment locales plugin → Vite plugin
5. Migrate Sentry plugin → Vite plugin
6. Remove Module Federation (or migrate to Vite federation plugin)
7. Update package.json scripts (serve → dev, build → build)
8. Verify: `vite build` produces equivalent output
9. Verify: `vite dev` HMR works
10. Verify: all 500+ tests pass with Vitest

**Risks:**
- Webpack-specific plugins (Module Federation, Sentry) may not have Vite equivalents
- PostCSS 7 → PostCSS 8 (Tailwind v2 → v4)
- Vue CLI's `transpileDependencies` → Vite's optimizeDeps

**Rollback:** Keep webpack config alongside Vite config. Switch back if blocked.

### Phase 2: State management (Vuex → Pinia) — 3-4 weeks

**Goal:** Replace Vuex 4 with Pinia 3, one store at a time.

**Steps:**
1. Install Pinia
2. Create Pinia store alongside Vuex (coexistence)
3. Migrate one store at a time (start with simplest)
4. Update components to use Pinia stores
5. Remove Vuex store once all migrated
6. Update tests

**Migration order (by complexity):**
1. Simple state (UI flags, theme) — 1 week
2. Domain stores (user, account) — 1 week
3. Complex stores (shipment, booking) — 1-2 weeks

**Risks:**
- Vuex decorators (@State, @Action, @Mutation) → Pinia composables
- TSyringe DI integration with Pinia
- Store interdependencies (store A reads from store B)

**Rollback:** Keep Vuex stores until Pinia migration is verified per store.

### Phase 3: Architecture simplification — ongoing

**Goal:** Simplify Clean Architecture (domain/data/app) for actively-changed modules only.

**Approach:**
- Don't rewrite stable modules. Only modernize when a module needs changes.
- New modules use simpler structure: composables + services + components
- Old modules keep their structure until touched

**Steps (per module):**
1. Identify module to migrate (only if actively changed)
2. Extract business logic from controllers → composables
3. Replace TSyringe DI with provide/inject or explicit params
4. Replace PrimeVue with shadcn/ui (if redesigning)
5. Update tests

**Risks:**
- 149 domain entities, 141 controllers — too many to migrate at once
- PrimeVue → shadcn/ui is a full UI rewrite per component

### Phase 4: UI modernization — ongoing

**Goal:** Update UI components to use Tailwind v4 + shadcn/ui.

**Approach:**
- Only migrate components that are being redesigned
- Keep PrimeVue for stable components
- New components use shadcn/ui primitives

## Migration Order (by value/effort ratio)

1. **Build tooling** (Vite) — highest ROI, lowest risk
2. **State management** (Pinia) — high ROI, medium risk
3. **Testing** (Vitest) — medium ROI, low risk (can do alongside Phase 1)
4. **Architecture** (per-module) — low ROI unless module needs changes
5. **UI** (shadcn) — low ROI unless redesigning

## What NOT to migrate

- Stable modules that rarely change (leave as-is)
- Feature flags (keep existing system, add new flags in new format)
- PrimeVue components that work (don't rewrite working UI)
- Webpack config for legacy builds (keep as fallback)

## Success metrics

- Dev build time < 5s (from ~30s with webpack)
- HMR < 100ms (from ~2s with webpack)
- Test run time < 30s (from ~2min with Jest)
- Zero regressions in migrated modules
- New modules use Vite + Pinia + Composition API

## Risks

| Risk | Mitigation |
|------|-----------|
| Webpack → Vite config incompatibility | Keep webpack config as fallback, migrate incrementally |
| Vuex → Pinia breaking changes | Migrate one store at a time, run tests per store |
| 1,150+ components to update | Only update components being changed, not all at once |
| 70+ feature flags | Keep existing flag system, add new flags in new format |
| Module Federation | Migrate to Vite federation plugin or remove if unused |
| Sentry integration | Use Vite Sentry plugin |
| Moment locales | Use date-fns or native Intl |

## Estimated timeline

- Phase 1 (Vite): 2-3 weeks
- Phase 2 (Pinia): 3-4 weeks
- Phase 3 (Architecture): ongoing (per-module)
- Phase 4 (UI): ongoing (per-module)

Total to full migration: 6-12 months (incremental, not big-bang)
EOF
echo "created"