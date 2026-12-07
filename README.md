# Medusa Migration Plan

Migration plan for rewriting Medusa (Vue CLI + Vuex + Webpack, 4,692 files) to SOTA Vue (Vite + Pinia + Composition API).

## Status: Plan only (no code)

## Key principle

Don't rewrite what works. Only modernize modules that need changes. Leave stable code alone.

## Phases

1. **Vite migration** (2-3 weeks) — build tooling only, no code changes
2. **Pinia migration** (3-4 weeks) — state management, one store at a time
3. **Architecture simplification** (ongoing) — per-module, only when touched
4. **UI modernization** (ongoing) — per-component, only when redesigned

## Docs

- [docs/MIGRATION-PLAN.md](docs/MIGRATION-PLAN.md) — full migration plan
