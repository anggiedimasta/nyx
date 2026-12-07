# Medusa v2 — Task List

## Phase 0 — Setup
- [ ] T0.1 Scaffold Vite + Vue 3.5 + Pinia + Tailwind v4 + Biome monorepo
- [ ] T0.2 Configure path aliases (@/ → src/)
- [ ] T0.3 Set up Vitest + Vue Test Utils
- [ ] T0.4 Set up Biome (lint + format)
- [ ] T0.5 Create core/ui/utils/app package structure
- [ ] T0.6 Set up CI (lint + typecheck + test + build)

## Phase 1 — Vite migration (build tooling only)
- [ ] T1.1 Install Vite + @vitejs/plugin-vue
- [ ] T1.2 Create vite.config.ts with path aliases
- [ ] T1.3 Migrate env vars (Dotenv → Vite env)
- [ ] T1.4 Migrate Moment locales → Vite plugin
- [ ] T1.5 Migrate Sentry → Vite plugin
- [ ] T1.6 Handle Module Federation (migrate or remove)
- [ ] T1.7 Update package.json scripts
- [ ] T1.8 Verify: vite build produces equivalent output
- [ ] T1.9 Verify: vite dev HMR works
- [ ] T1.10 Verify: all 500+ tests pass with Vitest

## Phase 2 — Pinia migration (state management)
- [ ] T2.1 Install Pinia
- [ ] T2.2 Migrate simple stores (UI flags, theme)
- [ ] T2.3 Migrate domain stores (user, account)
- [ ] T2.4 Migrate complex stores (shipment, booking)
- [ ] T2.5 Remove Vuex once all migrated
- [ ] T2.6 Update tests for migrated stores

## Phase 3 — Dead code removal
- [ ] T3.1 Run knip/ts-prune to find unused exports
- [ ] T3.2 Remove dead components
- [ ] T3.3 Remove dead stores
- [ ] T3.4 Remove dead utilities
- [ ] T3.5 Remove dead API clients

## Phase 4 — Folder cleanup
- [ ] T4.1 Establish folder convention document
- [ ] T4.2 Rename files to consistent naming
- [ ] T4.3 Merge "V" suffix components (keep V, delete old)
- [ ] T4.4 Move shared components to packages/ui/

## Phase 5 — Per-module modernization (ongoing)
- [ ] T5.1 Migrate one simple module as proof of concept
- [ ] T5.2 Migrate login/auth module
- [ ] T5.3 Migrate shipment list module
- [ ] T5.4 Migrate booking module
- [ ] T5.5 Migrate remaining modules (as needed)

## Phase 6 — i18n migration
- [ ] T6.1 Upgrade vue-i18n 8 → 9
- [ ] T6.2 Update setup code (createI18n)
- [ ] T6.3 Verify all translations work

## Phase 7 — Performance
- [ ] T7.1 Measure before/after build times
- [ ] T7.2 Measure before/after bundle sizes
- [ ] T7.3 Measure before/after test run times
- [ ] T7.4 Optimize (tree-shaking, code splitting)

## v2 (gated behind Phase 1-2 completion)
- [ ] PrimeVue → shadcn-vue (per-module, not all at once)
- [ ] Module Federation migration
- [ ] Sentry integration update
- [ ] Service worker / PWA migration
