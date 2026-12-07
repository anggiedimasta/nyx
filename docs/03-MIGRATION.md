# Migration Plan

## Current State (legacy medusa)

- **Framework:** Vue 3.5 + Vuex 4 + Vue CLI (webpack)
- **UI:** PrimeVue + Tailwind CSS v2.2.17 (PostCSS 7 compat)
- **State:** Vuex with TypeScript decorators
- **DI:** TSyringe
- **Testing:** Jest + Vue Test Utils
- **Scale:** 4,692 source files, 149 entities, 141 controllers, 1,150+ components, 500+ tests, 70+ feature flags

## Target State (SOTA)

- **Framework:** Vue 3.5 (Composition API, `<script setup>`, Vapor mode)
- **Build:** Vite 6+ (Rolldown)
- **State:** Pinia 3
- **UI:** Tailwind CSS v4 + shadcn-vue
- **Testing:** Vitest + Vue Test Utils
- **Linting:** Biome 2.x
- **Package manager:** Bun

## Strategy: Clean break, not incremental

1. Create fresh repo with SOTA stack
2. Migrate one module at a time from old medusa → medusa-v2
3. Old medusa keeps running in production
4. Switch traffic when medusa-v2 is complete

## Migration Phases

### Phase 1: Build tooling (Vite migration) — 2-3 weeks

**Goal:** Replace Vue CLI (webpack) with Vite. No code changes. Just build config.

1. Install Vite + @vitejs/plugin-vue
2. Create vite.config.ts with path aliases
3. Migrate env vars (Dotenv → Vite env)
4. Migrate Moment locales → Vite plugin
5. Migrate Sentry → Vite plugin
6. Handle Module Federation (migrate or remove)
7. Update package.json scripts
8. Verify: `vite build` produces equivalent output
9. Verify: `vite dev` HMR works
10. Verify: all 500+ tests pass with Vitest

**Risks:** Webpack plugins may not have Vite equivalents. PostCSS 7 → 8 (Tailwind v2 → v4).

**Rollback:** Keep webpack config alongside Vite. Switch back if blocked.

### Phase 2: State management (Vuex → Pinia) — 3-4 weeks

**Goal:** Replace Vuex 4 with Pinia 3, one store at a time.

1. Install Pinia
2. Create Pinia store alongside Vuex (coexistence)
3. Migrate one store at a time (start with simplest)
4. Update components to use Pinia stores
5. Remove Vuex store once all migrated
6. Update tests

**Migration order:** Simple state (UI flags) → Domain stores (user, account) → Complex stores (shipment, booking)

**Rollback:** Keep Vuex stores until Pinia migration is verified per store.

### Phase 3: Architecture simplification — ongoing

**Goal:** Simplify Clean Architecture for actively-changed modules only.

- Don't rewrite stable modules. Only modernize when a module needs changes.
- New modules use simpler structure: composables + services + components
- Old modules keep their structure until touched

### Phase 4: UI modernization — ongoing

**Goal:** Update UI components to use Tailwind v4 + shadcn-vue.

- Only migrate components that are being redesigned
- Keep PrimeVue for stable components
- New components use shadcn-vue primitives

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

## Feature flag strategy

1. Keep existing Unleash/Rox flags working — don't migrate the flag system
2. New code uses the same flag checks: `if (isFlagEnabled('flag-booking-v4'))`
3. Gradual migration — flags that control migrated modules can be removed once complete
4. No new flags in old format — new features use simpler config

## Testing strategy

1. Vitest is Jest-compatible — most tests run with minimal changes
2. Run both test suites in parallel during migration
3. Migrate tests alongside code — when a module migrates, its tests migrate too
4. Don't rewrite tests — only update imports and config
5. Maintain 80%+ coverage during migration

## Rollback plan

- **Phase 1 (Vite):** Keep webpack config alongside Vite. Switch back by changing package.json scripts.
- **Phase 2 (Pinia):** Keep Vuex stores until Pinia migration is verified per store. Stores can coexist.
- **Phase 3 (Architecture):** Old modules keep their structure. Only new modules use new structure.
- **Full rollback:** `git revert` the migration commit. Old code still works.

## CI/CD changes

| Step | Before | After |
|------|--------|-------|
| Build | `npm run build` (webpack) | `vite build` |
| Test | `jest` | `vitest run` |
| Lint | `eslint` | `biome check` |
| Format | `prettier` | `biome format` |
| Type check | `tsc --noEmit` | Same (faster with Vite) |

## i18n migration

- vue-i18n 8 → 9: Composition API support, better TS
- Locale files: JSON → same format, no changes needed
- Translation keys: same, no changes needed
- Only the setup code changes (`createI18n` vs `new VueI18n`)

## Performance benchmarks (before/after)

| Metric | Before (webpack) | Target (Vite) |
|--------|-----------------|---------------|
| Dev build | ~30s | < 5s |
| HMR | ~2s | < 100ms |
| Production build | ~3min | < 1min |
| Test run | ~2min | < 30s |
| Bundle size | ~2MB | < 1.5MB (tree-shaking) |

## Deployment strategy

1. Blue-green deployment — run old and new versions side by side
2. Feature flag gating — use existing flags to control which version serves which users
3. Gradual rollout — 5% → 25% → 50% → 100% traffic to new version
4. Rollback — switch traffic back to old version if issues detected
5. Monitoring — error rate, latency, user complaints during rollout

## Team onboarding

1. README — setup instructions (bun install, bun dev, bun test)
2. Architecture doc — Clean Architecture layers, what goes where
3. Code examples — 3-5 examples of common patterns (component, store, API call)
4. Lint rules — Biome config with explanations
5. PR template — checklist for new code (standards, tests, types)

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
echo "created 03-MIGRATION.md"