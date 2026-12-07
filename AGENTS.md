# Medusa v2 — Agent & Contributor Guide

## Project Overview

**Repository:** medusa-v2
**Status:** Design phase (docs only, no code yet)
**Purpose:** SOTA Vue migration of Medusa (Vue CLI + Vuex + Webpack → Vite + Pinia + Composition API)
**Legacy repo:** `lionparcel/medusa` (untouched, stays in production)

## Stack (target)

| Layer | Stack |
|-------|-------|
| Build | Vite 6+ (Rolldown), Bun |
| Framework | Vue 3.5 (Composition API, `<script setup>`, Vapor mode) |
| State | Pinia 3 |
| Styling | Tailwind CSS v4, shadcn-vue |
| Testing | Vitest 3, Vue Test Utils 2, Playwright |
| Linting | Biome 2.x (replaces ESLint + Prettier) |
| Types | TypeScript 5.7+ (strict) |
| Validation | Zod |
| API client | ofetch |
| i18n | vue-i18n 9 |
| Icons | Lucide |

## Repository layout (planned)

```
medusa-v2/
├── packages/
│   ├── core/          # Pure TS: domain entities, Zod schemas, validators
│   ├── ui/            # Shared UI components (shadcn-vue + Tailwind)
│   ├── utils/         # Shared utilities (date, format, etc.)
│   └── app/           # Main Vue application (stores, views, router, API)
├── docs/              # Architecture, migration plan, component mapping, tasks
├── package.json       # Bun workspaces root
├── biome.json         # Shared lint/format config
└── tsconfig.json      # Shared TS config
```

## Architecture

Clean Architecture (domain/data/app) preserved. Only implementation modernized.

- **Domain:** Pure business logic, no framework deps. Zod schemas = types + validation.
- **Data:** API clients (ofetch), mappers, persistence.
- **App:** Vue components, Pinia stores, router, views.

## Conventions

- `<script setup lang="ts">` always. No class components, no decorators.
- Pinia stores use composition API style (`defineStore('name', () => {...})`).
- Biome for lint + format (`bun run biome check --write .`).
- Tailwind v4 (CSS-first, no `tailwind.config.js`).
- Zod for all domain entity validation.
- `provide`/`inject` or explicit params instead of TSyringe DI.

## Key rules

- Don't rewrite what works. Only modernize modules that need changes.
- Keep old medusa running. Switch traffic only when v2 is complete.
- Only migrate components when their module is being modernized.
- Keep PrimeVue for high-effort components (DataTable, Tree, Editor) until clear replacement.
- Feature flags stay in Unleash/Rox — don't migrate the flag system.
- Run both test suites (Jest + Vitest) in parallel during migration.

## Docs

- [docs/README.md](docs/README.md) — Index of all docs
- [docs/01-STACK.md](docs/01-STACK.md) — SOTA stack, Biome, Vite, Tailwind v4
- [docs/02-ARCHITECTURE.md](docs/02-ARCHITECTURE.md) — Clean Architecture, monorepo, component architecture
- [docs/03-MIGRATION.md](docs/03-MIGRATION.md) — Phased migration plan, risks, timeline
- [docs/04-COMPONENTS.md](docs/04-COMPONENTS.md) — PrimeVue → shadcn-vue mapping (95 components)
- [docs/05-OPERATIONS.md](docs/05-OPERATIONS.md) — Testing, benchmarks, onboarding, scope
- [docs/06-DECISIONS.md](docs/06-DECISIONS.md) — 18 decisions (D1-D18)
- [docs/07-TASKS.md](docs/07-TASKS.md) — 7 phases, 40+ tasks
EOF
echo "created AGENTS.md"