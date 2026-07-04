# Next.js App — Component / hook / lib separation

## Principle

**Hooks orchestrate** (call `bff()`, call lib transformers, manage state, expose handlers). **Lib does heavy lifting** (transforms, validators, formatters, lookup tables). **Components are pure JSX composition** (markup, layout, trivial inline event handlers, subcomponents).

## Four rules

**Rule 1 — Components must not call APIs directly.** All `bff()` and `fetch('/api/...')` calls live in per-feature hooks at `apps/<app>/src/hooks/use-<feature>.ts`.

> **Carve-out:** an unauthenticated public endpoint called by a single form (e.g. `login-form.tsx` calling `/api/auth/login`) may stay inline. Extract a hook the moment a second component needs to share state, errors, or refresh logic.

**Rule 2 — Lib modules own data transformation. Schemas live in `/schemas`. Data types live in `/models`.** Anything that transforms a fetch response, formats values for display, or converts between API shape and UI shape lives in `apps/<app>/src/lib/<feature>/` (or `apps/<app>/src/lib/format/` for cross-cutting formatters). Lib modules are pure: no React imports, no hooks, no JSX. They export functions and constants.

Zod schemas (form validation, response validation) live in `apps/<app>/src/schemas/<name>.schema.ts` — flat, one file per schema, suffixed `.schema.ts`. Schemas are imported by both forms (`useZodForm(schema)`) and any lib validators that need them.

**All non-trivial data types — domain entities, API page envelopes, and UI-row shapes derived from those entities — live in `apps/<app>/src/models/<entity>.ts`.** One file per entity, named after the entity (singular: `customer.ts`, not `customers.ts`). The app owns its own data type definitions; do not inline entity shapes in BFF routes, hooks, components, or mock-data files. Form-input types stay in `/schemas` because they're inferred from the Zod schema there.

> **What does NOT go in `/models`:** hook contracts (`UseCustomersResult`), component prop interfaces, store-internal state (`AuthState`), formatter output types, and module-internal aliases. These stay co-located with the code that defines them.

**A type has a single source of truth — never re-export it from elsewhere.** When a type lives in `models/user.ts`, every consumer imports it directly from `@/models/user`. Do not add `export type { User } from '@/models/user'` lines to component files, barrel files, or compatibility shims. Re-exports duplicate the apparent origin, confuse go-to-definition and grep, and rot into permanent indirection. When a type moves (e.g., inline → `/models`), update every importer's path in the same PR — do not leave a compatibility re-export behind.

**Rule 3 — Inside components, the only functions allowed are functions that return another component** (subcomponents, render helpers). No data-massaging helpers, no formatters, no event-handler factories.

> **Carve-out:** trivial inline event handlers like `onClick={() => setOpen(true)}` are fine — the rule targets named functions and multi-line lambdas that do data work.
>
> **Stays in the component:** `useZodForm(schema)` wiring, `useWatch` + `safeParse` `isValid` derivations, local UI state (`useState` for hover, open/close, focus). These are JSX-side glue, not data work.
>
> **Feature-local lookup tables:** maps like payment-method → icon/label, role → display name, status → Badge tone are **data**, not JSX. They live in `apps/<app>/src/lib/<feature>/` (e.g. `lib/<feature>/status-maps.ts`), not inside the component file — even when only one component consumes them today.

**Rule 4 — Fetch responses come back in the shape the component expects.** The transform runs inside the per-feature hook, after `bff()` returns and before storing in state. Components consume already-shaped data; never `.map()` raw API rows into UI rows inside JSX.

## Sub-component extraction

Sub-components are allowed inside a feature component file, but only when they are small (≤ ~40 lines), single-use, and obviously local glue (e.g. a `LoadingState` / `ErrorState` shown in one place). The moment a sub-component:

- exceeds ~60 lines, or
- accepts more than 3-4 props, or
- has its own `useState`/`useEffect` of substance, or
- is reused (even by a sibling),

it moves to its own file under `apps/<app>/src/components/<feature>/<sub-component>.tsx`. The parent component file should read like a single page of composition, not a 600-line scroll.

## Layout

```
apps/<app>/src/
├── models/                        # all domain data types, flat (one file per entity)
│   ├── customer.ts                # entity + page envelope + UI-row shapes
│   ├── service.ts
│   └── user.ts                    # CurrentUser, UserRole
├── schemas/                       # all Zod schemas, flat
│   ├── login.schema.ts
│   └── customer-form.schema.ts
└── lib/
    ├── http-client.ts             # bff() wrapper
    ├── format/                    # cross-cutting formatters
    │   ├── currency.ts
    │   ├── duration.ts
    │   └── date.ts
    └── <feature>/                 # mirrors hooks/use-<feature>.ts and components/<feature>/
        ├── transformers.ts        # API-shape → UI-shape mappers (functions only)
        ├── status-maps.ts         # lookup tables (status → label, status → tone)
        └── utils.ts               # pure date builders, computations
```

**Cross-cutting vs feature-local formatters:** anything that could be useful in 2+ features (currency, duration, relative date) lives in `lib/format/`. Anything tied to a single feature's data model lives in `lib/<feature>/`. Promote to `lib/format/` only when a 2nd feature consumes it — never speculatively.

## Before / after — extracted helper

```ts
// Before — formatter inside the component
function DetailDrawer({ row }: Props) {
  function brl0(n: number) {
    return n.toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
  }
  return <span>{brl0(row.grossTotal)}</span>;
}

// After — formatter in lib, component consumes it
import { formatBRL0 } from '@/lib/format/currency';
function DetailDrawer({ row }: Props) {
  return <span>{formatBRL0(row.grossTotal)}</span>;
}
```

## Before / after — fetch transform

```ts
// Before — hook returns raw rows; component would .map() at render time
useEffect(() => {
  bff(url).then(r => r.json()).then((json) => setRows(json.data));
}, []);

// After — hook owns the transform; component consumes UI-shape
import { toRow } from '@/lib/<feature>/transformers';
useEffect(() => {
  bff(url)
    .then(r => r.json())
    .then((json: Page) => setRows((json.data ?? []).map(toRow)));
}, []);
```

## Before / after — form schema

```ts
// Before — schema inlined in form component
const schema = z.object({ name: z.string().min(2), email: z.string().email() });
export function CreateCustomerForm() { const methods = useZodForm(schema); /* ... */ }

// After — schema in /schemas, wiring stays in component
import { customerFormSchema } from '@/schemas/customer-form.schema';
export function CreateCustomerForm() { const methods = useZodForm(customerFormSchema); /* ... */ }
```

## Test isolation per layer

Each layer owns its own tests, scoped to its own responsibility. **A failure in one layer must not break tests in another layer.** This is what enables refactoring with confidence.

| Layer | Source | Test path | What to assert | What NOT to assert |
|---|---|---|---|---|
| **lib** | `src/lib/<feature>/*.ts`, `src/lib/format/*.ts` | `tests/lib/<feature>/<file>.spec.ts` | Pure-function input → output. No React. | Hook orchestration, component rendering. |
| **hook** | `src/hooks/use-<feature>.ts` | `tests/hooks/use-<feature>.spec.ts` | State transitions, fetch wiring (mock `bff`), error handling, derived values. Use `renderHook` from `@testing-library/react`. | Internal lib transformer logic — assume it returns what its own tests prove it returns. |
| **component** | `src/components/**/*.tsx` | `tests/components/**/*.spec.tsx` | Rendering, user interaction, conditional UI, accessibility. Pass already-shaped data via props or via a mocked hook. | Transformer math, schema validation, hook fetch logic. |
| **schema** | `src/schemas/*.schema.ts` | `tests/schemas/<name>.spec.ts` | Optional. Add when the schema has non-trivial refinements (regex, transforms, conditional logic). Trivial schemas are exercised through the form component test that drives invalid input. | n/a — when the schema is trivial, skip the dedicated test entirely. |
| **BFF route** | `src/app/api/**/route.ts` | `tests/app/api/**/route.spec.ts` | Status forwarding, cookie behavior, payload shaping. `@jest-environment node`. Mock upstream `fetch`. | Hook or component behavior. |
| **models** | `src/models/*.ts` | — | **No tests.** Types only, no runtime. | n/a |

**Cross-layer leakage to avoid:**
- A component test calling a transformer directly to assert on its result. If you need a fixture, *use* the transformer to build the fixture — don't *assert* on its output. The lib test owns those assertions.
- A hook test asserting on the shape of a transformer's return. The hook test asserts that the hook called the transformer with the right input and stored what came back; it does not re-verify the transform.
- A test file misfiled under the wrong layer. When you move code between layers, move the test with it.

**Fixture imports vs logic-under-test imports:** importing a fixture builder from a component test to construct a row fixture is fine. Importing it to assert *what it produces* belongs in the lib test. The line is whether the test would still pass if the imported function's internal logic changed but its return type did not.
