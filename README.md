# Unified Rules

Apply to any project using the same stack:

- **Monorepo**: Turborepo with `apps/api` (NestJS + Prisma + Zod) and `apps/<app>` (Next.js App Router) + `packages/ui` design system
- **Auth**: JWT access token (Zustand) + httpOnly refresh cookie, BFF proxy pattern
- **Testing**: Jest, Testing Library, supertest

## Files

| File                                                               | Covers                                                                                                                                                    |
| ------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`nestjs-module-organization.md`](./nestjs-module-organization.md) | Module roots (`core/` vs `client/`), folder structure, service/repository rules, orchestration methods, models/DTOs, inline-type smells, shared `common/` |
| [`unit-tests.md`](./unit-tests.md)                                 | API unit tests: structure, `randomUUID()` ids, `toMatchObject` assertions, mocking rules                                                                  |
| [`integration-tests.md`](./integration-tests.md)                   | API integration tests: app setup, DB cleanup, seeding, tokens, endpoint coverage matrix                                                                   |
| [`nextjs-components.md`](./nextjs-components.md)                   | Three-tier component structure, design-system primitives, `<Link>` navigation, styling                                                                    |
| [`nextjs-architecture.md`](./nextjs-architecture.md)               | Component / hook / lib separation, `models/` `schemas/` `lib/` layout, sub-component extraction, per-layer test isolation                                 |
| [`nextjs-data-fetching.md`](./nextjs-data-fetching.md)             | Per-feature hooks, mutations hydrate from response, avoiding duplicated requests, effect dependencies                                                     |
| [`nextjs-bff-http.md`](./nextjs-bff-http.md)                       | `bff()` HTTP client (cache, TTL, coalescing, `invalidate`), BFF routes, env access, store, middleware                                                     |
| [`nextjs-loading-states.md`](./nextjs-loading-states.md)           | `loading.tsx` convention + gating pages on `isInitialLoading`                                                                                             |
| [`nextjs-testing.md`](./nextjs-testing.md)                         | Component/BFF-route tests, mocking rules, no-branching rule, ids, hook ↔ spec pairing                                                                     |
| [`accessibility.md`](./accessibility.md)                           | Interactive controls, visible focus, ARIA state, motion, semantic structure, review checklist                                                             |
| [`i18n.md`](./i18n.md)                                             | UI language consistency (product language vs code language)                                                                                               |
| [`storybook.md`](./storybook.md)                                   | Page stories import the real page, mandatory story exports, fixtures                                                                                      |
| [`observability-logging.md`](./observability-logging.md)           | OTel + pino stack, redact list 3-place sync, PII masking layers, domain metrics workflow                                                                  |
| [`pixel-match-spec-checklist.md`](./pixel-match-spec-checklist.md) | The 8 upfront decisions a pixel-match spec must carry                                                                                                     |

## Adapting to a project

These rules use generic placeholders. When adopting in a project, map them once in the project's own `CLAUDE.md` / rules index:

| Placeholder                                               | Replace with                                                                                        |
| --------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `@org/ui`                                                 | The design-system package (`@hub/ui`, `@inclient/ui`, …)                                            |
| `var(--ds-*)`                                             | The project's CSS token prefix (`--ic-*`, …) and real token names from `packages/ui/src/tokens.css` |
| "product language" (i18n)                                 | The product's UI language (both source projects: pt-BR)                                             |
| "spec author" / "implementer"                             | The project's planner/dev agents or roles (e.g. Dorothy / Ada)                                      |
| Domain examples (`customer`, `session`, `appointment`, …) | The project's own entities                                                                          |

## Conflict resolutions made during unification

1. **`$transaction` in repositories** — mentorship forbade it; inclient allowed atomic multi-table writes inside a repository method. The unified rule adopts the mentorship ban: each repository manages exactly one table, and `$transaction` would let one repository write to tables it does not own. Multi-step sequences are composed in the service layer from single-table repository calls, with all validation done in the service before any write; when parent + children must be atomic, the parent table's repository uses a single Prisma nested write.
2. **Mutation cache invalidation** — mentorship's `bff()` has a built-in GET cache + `invalidate(pattern)`; inclient relies on natural refetch-on-mount. Unified: the cache layer is the recommended pattern; if the wrapper has no cache yet, the "do not `refetch()` after mutations" rule still stands.
3. **Hook ↔ spec pairing enforcement** — mentorship enforces via Husky pre-commit; inclient via code review. Unified: the rule is same-commit pairing; pre-commit automation is the recommended enforcement when available.
4. **Language** — files originally mixed pt-BR and English. Unified rules are in English (code-facing); the i18n rule governs UI strings in the product language.
