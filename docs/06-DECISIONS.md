# Decisions & Implementation Log

## Status: Design phase (no implementation yet)

This log tracks implementation progress, decisions, and changes made during the migration.

---

## Decisions

| # | Decision | Rationale |
|---|----------|-----------|
| D1 | Clean break, not incremental migration. Legacy medusa stays untouched. | Avoids coexistence complexity, clean git history |
| D2 | Biome over ESLint + Prettier | Single tool, 10x faster, zero config conflicts |
| D3 | Vite over webpack | 10x faster builds, instant HMR |
| D4 | Pinia over Vuex | Simpler API, no mutations, better TS |
| D5 | Tailwind v4 over v2 | CSS-first config, no PostCSS |
| D6 | shadcn-vue over PrimeVue (for migrated modules only) | Full control, Tailwind-native |
| D7 | Monorepo (core/ui/utils/app) | Shared packages, no publish step |
| D8 | Keep Clean Architecture (domain/data/app) | Only modernize implementation, not architecture |
| D9 | Don't migrate what works | Stable modules stay in old medusa until touched |
| D10 | Feature flags stay in Unleash/Rox | Don't migrate the flag system |
| D11 | Vitest over Jest | Vite-native, same API, faster |
| D12 | Zod for runtime validation + type inference | Type-safe, composable |
| D13 | ofetch over Axios | Smaller, fetch-based, auto-retry |
| D14 | Provide/inject over TSyringe | Simpler, less magic, easier to test |
| D15 | Composition API + `<script setup>` over class components | Less boilerplate, better TS inference |
| D16 | date-fns over moment.js | Tree-shakeable, immutable |
| D17 | Keep PrimeVue for high-effort components (DataTable, Tree, Editor) | Don't migrate until clear replacement exists |
| D18 | Promote local → global only at 3+ usages | Avoid premature abstraction |

## What's NOT covered (execution discoveries)

These can only be found during actual migration:
- Specific webpack plugin incompatibilities
- TSyringe → provide/inject edge cases
- Vuex store interdependencies
- Module Federation migration details
- Sentry integration specifics
- Axios → ofetch feature gaps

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
EOF
echo "created 06-DECISIONS.md"