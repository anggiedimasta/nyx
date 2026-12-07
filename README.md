# Medusa v2 — SOTA Vue Migration

Migration plan and SOTA stack reference for rewriting Medusa (Vue CLI + Vuex + Webpack) to SOTA Vue (Vite + Pinia + Composition API + Biome).

## Status: Docs only (no code)

## Philosophy

- **Keep Clean Architecture.** Domain/data/app layers stay. Only modernize implementation details.
- **Don't rewrite what works.** Incremental migration, not big-bang.
- **Biome over ESLint+Prettier.** Single tool, 10x faster, zero config conflicts.
- **Vite first.** Highest ROI, zero code changes needed.

## Docs

- [docs/SOTA-STACK.md](docs/SOTA-STACK.md) — Full SOTA stack, Biome config, Clean Architecture patterns, migration strategy
- [docs/MIGRATION-PLAN.md](docs/MIGRATION-PLAN.md) — Phased migration plan (6-12 months)
