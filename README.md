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

- [docs/README.md](docs/README.md) — Index of all docs
- [docs/01-STACK.md](docs/01-STACK.md) — SOTA stack, Biome, Vite, Tailwind v4
- [docs/02-ARCHITECTURE.md](docs/02-ARCHITECTURE.md) — Clean Architecture, monorepo, component architecture
- [docs/03-MIGRATION.md](docs/03-MIGRATION.md) — Phased migration plan, risks, timeline
- [docs/04-COMPONENTS.md](docs/04-COMPONENTS.md) — PrimeVue → shadcn-vue mapping (95 components)
- [docs/05-OPERATIONS.md](docs/05-OPERATIONS.md) — Testing, benchmarks, onboarding, scope
- [docs/06-DECISIONS.md](docs/06-DECISIONS.md) — 18 decisions (D1-D18)
- [docs/07-TASKS.md](docs/07-TASKS.md) — 7 phases, 40+ tasks
