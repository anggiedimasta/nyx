# Medusa v2 — Documentation Index

## Clean-break experimental migration: Vue CLI + Vuex + Webpack → SOTA Vue (Vite + Pinia + Composition API)

Legacy medusa repo is untouched. This is a separate experimental repo.

## Docs

| # | File | Content |
|---|------|---------|
| 01 | [01-STACK.md](01-STACK.md) | SOTA stack (build, framework, styling, testing, utilities), Biome config, Vite config, Tailwind v4, deprecated tools |
| 02 | [02-ARCHITECTURE.md](02-ARCHITECTURE.md) | Clean Architecture layers, monorepo structure, component architecture (merge, composition, versioning, local→global) |
| 03 | [03-MIGRATION.md](03-MIGRATION.md) | Migration plan, phases, strategy, rollback, what NOT to migrate, CI/CD, feature flags, i18n, benchmarks, deployment, onboarding |
| 04 | [04-COMPONENTS.md](04-COMPONENTS.md) | PrimeVue → shadcn-vue mapping (95 components), prop/event mapping, characteristics, migration priority |
| 05 | [05-OPERATIONS.md](05-OPERATIONS.md) | Testing strategy, performance benchmarks, team onboarding, scope boundaries |
| 06 | [06-DECISIONS.md](06-DECISIONS.md) | Implementation log, 14 decisions (D1-D14), template for future entries |
| 07 | [07-TASKS.md](07-TASKS.md) | 7 phases, 40+ tasks with checkboxes |

## Status

**Design phase (docs only, no code yet).** Ready to start Phase 0 (setup) when approved.
EOF
echo "created index"