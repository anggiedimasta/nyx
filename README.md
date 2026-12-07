# Medusa v2 — Experimental SOTA Migration

A clean-break experimental rewrite of Medusa (Vue CLI + Vuex + Webpack, 4,692 files) to SOTA Vue (Vite + Pinia + Composition API).

**Legacy medusa repo is untouched.** This is a separate experimental repo.

## Status: Docs only (no code yet)

## Strategy: Clean break, not incremental migration

1. Create fresh repo with SOTA stack
2. Migrate one module at a time from old medusa → medusa-v2
3. Old medusa keeps running in production
4. Switch traffic when medusa-v2 is complete

## Why clean break?

- No "V suffix" confusion (old Modal vs ModalV)
- No coexistence complexity (Vuex + Pinia in same codebase)
- Clean git history (no migration commits mixed with features)
- SOTA patterns from day one (no legacy constraints)
- Old medusa stays as-is (zero risk to production)

## What gets migrated

Only modules that need changes. Stable modules stay in old medusa until they need updates.

## Docs

- [docs/SOTA-STACK.md](docs/SOTA-STACK.md) — Full SOTA stack, Biome config, Clean Architecture, monorepo structure
- [docs/MIGRATION-PLAN.md](docs/MIGRATION-PLAN.md) — Phased migration plan
- [docs/PRIMEVUE-MAPPING.md](docs/PRIMEVUE-MAPPING.md) — PrimeVue → shadcn-vue component mapping (with props/events)
