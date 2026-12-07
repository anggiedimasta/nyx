# Operations

## Testing strategy (500+ tests)

1. **Vitest is Jest-compatible** — most tests run with minimal changes
2. **Run both test suites in parallel** during migration (Jest for old, Vitest for new)
3. **Migrate tests alongside code** — when a module migrates, its tests migrate too
4. **Don't rewrite tests** — only update imports and config, not test logic
5. **Coverage threshold** — maintain 80%+ coverage during migration (don't let it drop)

### What to test

| Type | What | Tool |
|------|------|------|
| Unit | Pure functions, validators, mappers | Vitest |
| Component | Vue components (render, props, events) | Vitest + Vue Test Utils |
| Integration | Store + API (mocked) | Vitest |
| E2E | Critical user flows | Playwright |

### Test migration checklist

- [ ] Update `jest.config.js` → `vitest.config.ts`
- [ ] Update `@vue/test-utils` imports (mostly same API)
- [ ] Update `moduleNameMapper` → `resolve.alias` in Vite config
- [ ] Update `transform` (Babel) → Vite handles natively
- [ ] Update `setupFiles` → `vitest.setup.ts`
- [ ] Run tests, fix failures one by one

## Performance benchmarks (before/after)

| Metric | Before (webpack) | Target (Vite) |
|--------|-----------------|---------------|
| Dev build | ~30s | < 5s |
| HMR | ~2s | < 100ms |
| Production build | ~3min | < 1min |
| Test run | ~2min | < 30s |
| Bundle size | ~2MB | < 1.5MB (tree-shaking) |

## Team onboarding

1. **README** — setup instructions (bun install, bun dev, bun test)
2. **Architecture doc** — Clean Architecture layers, what goes where
3. **Code examples** — 3-5 examples of common patterns (component, store, API call)
4. **Lint rules** — Biome config with explanations
5. **PR template** — checklist for new code (standards, tests, types)

### New developer checklist

- [ ] Clone repo
- [ ] `bun install`
- [ ] `bun run dev` (verify app runs)
- [ ] `bun run test` (verify tests pass)
- [ ] `bun run lint` (verify lint passes)
- [ ] Read `docs/02-ARCHITECTURE.md` (understand structure)
- [ ] Read `docs/04-COMPONENTS.md` (understand component mapping)
- [ ] Create first PR (small change, follow PR template)

## Scope boundaries

### What's covered (planning docs)

- SOTA stack selection
- Migration strategy and phases
- Component mapping (PrimeVue → shadcn-vue)
- Component architecture (merge, composition, versioning)
- Monorepo structure
- CI/CD changes
- Testing strategy
- Rollback plan
- Feature flag strategy
- Performance benchmarks
- Deployment strategy
- Team onboarding

### What's NOT covered (execution discoveries)

- Actual code migration (implementation, not planning)
- Performance profiling (needs real data from production)
- User acceptance testing (needs real users)
- Infrastructure changes (Kubernetes, CDN, etc.)
- Specific webpack plugin incompatibilities
- TSyringe → provide/inject edge cases
- Vuex store interdependencies
- Module Federation migration details
- Sentry integration specifics

These are discovered during implementation, not plannable in advance.
EOF
echo "created 05-OPERATIONS.md"