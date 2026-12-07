# Medusa v2 — Implementation Log

## Status: Design phase (no implementation yet)

This log tracks implementation progress, decisions, and changes made during the migration.

---

## 2026-12-07 — Initial setup

### Created
- Repo: `anggiedimasta/medusa-v2`
- README.md — project overview, clean-break strategy
- docs/MIGRATION-PLAN.md — 4-phase migration plan
- docs/SOTA-STACK.md — SOTA stack reference, Biome config, monorepo structure, migration strategy
- docs/PRIMEVUE-MAPPING.md — 95 components mapped, prop/event mapping, migration priority
- docs/TASKS.md — 7 phases, 40+ tasks with checkboxes

### Decisions
- **D1:** Clean break, not incremental migration. Legacy medusa stays untouched.
- **D2:** Biome over ESLint + Prettier (single tool, 10x faster)
- **D3:** Vite over webpack (10x faster builds, instant HMR)
- **D4:** Pinia over Vuex (simpler, no mutations, better TS)
- **D5:** Tailwind v4 over v2 (CSS-first, no PostCSS config)
- **D6:** shadcn-vue over PrimeVue (full control, Tailwind-native) — but only for migrated modules
- **D7:** Monorepo (core/ui/utils/app) — shared packages, no publish step
- **D8:** Keep Clean Architecture (domain/data/app layers) — only modernize implementation
- **D9:** Don't migrate what works — stable modules stay in old medusa until touched
- **D10:** Feature flags stay in Unleash/Rox — don't migrate the flag system
- **D11:** Vitest over Jest (Vite-native, same API)
- **D12:** Zod for runtime validation + type inference
- **D13:** ofetch over Axios (smaller, fetch-based)
- **D14:** Provide/inject over TSyringe (simpler DI)

### Component mapping summary
- 95 components used 10+ times in medusa
- 20+ PrimeVue components mapped with prop/event details
- 40+ medusa custom components (Lp*, *V) identified
- "V" suffix pattern: newer versions exist alongside old ones
- Migration priority: low-effort first, keep PrimeVue for high-effort

### What's NOT covered (execution discoveries)
- Specific webpack plugin incompatibilities
- TSyringe → provide/inject edge cases
- Vuex store interdependencies
- Module Federation migration details
- Sentry integration specifics

---

## Template for future entries

### YYYY-MM-DD — [Phase/Task]

**Changed:**
- What was done

**Decisions:**
- D#: Description

**Issues found:**
- What broke or didn't work as expected

**Next steps:**
- What to do next
