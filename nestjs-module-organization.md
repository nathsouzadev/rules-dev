# NestJS Module Organization

## Root directory: `core/` vs `client/`

The `apps/api/src/` tree has two parallel module roots:

- **`apps/api/src/core/<module-name>/`** — domain modules. These own business rules, persist state in the project's Postgres, and represent the application's vocabulary.
- **`apps/api/src/client/<provider>/`** — external integrations. These exist primarily to talk to a third-party provider whose SLA, contracts, and lifecycle are outside our control (calendar APIs, payment gateways, transactional email providers, S3, etc.).

**Rule:** if the module's primary responsibility is "speak to an external system", it lives in `client/`. If its primary responsibility is "encode our domain", it lives in `core/`. A table that exists only to support an integration (e.g. stored provider credentials) is owned by the `client/` module — it is an implementation detail of the integration, not a `core/` domain.

Both roots use the same internal structure below. Every new external-provider module MUST follow this convention.

### `client/` modules never own a controller

`client/` modules are pure integration modules — service + repository + models/dto only. They never declare a controller or expose HTTP routes directly.

When an external integration must be reachable over HTTP, a **`core/` module owns the controller** and injects the `client/` service to delegate the actual provider calls. Domain logic (CSRF state, orchestration, flow control) lives in the `core/` service; the `client/` service stays focused on speaking to the external API.

### Controllers have no unit test

Controllers are thin delegators — they receive an HTTP request, call one method on the injected service, and return the result. There is no business logic to unit-test. Their HTTP contract (status codes, redirects, auth enforcement, validation) is verified by integration tests under `apps/api/test/<module>/`.

If you feel the urge to write a unit test for a controller method, that is the signal the logic is in the wrong layer — move it to the service and test it there. No `*.controller.spec.ts` files should exist.

## Folder structure

Each feature lives under `apps/api/src/core/<module-name>/` (domain) or `apps/api/src/client/<provider>/` (external integration):

```
module-name/
├── module-name.module.ts
├── module-name.controller.ts        # only when HTTP endpoints are needed
├── services/
│   ├── module-name.service.ts
│   └── module-name.service.spec.ts
├── repository/
│   ├── module-name.repository.ts
│   └── module-name.repository.spec.ts
├── models/
│   └── module-name.model.ts         # Zod schemas and inferred types
├── dto/
│   ├── create-module-name.dto.ts
│   └── list-module-name.query.dto.ts
├── guards/                          # only when needed
├── strategies/                      # only when needed
└── decorators/                      # only when needed
```

Services always live under `services/`, even when there is only one. When a module hosts more than one controller, each controller has its own service file in `services/`, named 1:1 with the controller (`admin-users.controller.ts` ↔ `services/admin-users.service.ts`). Each service has a single clear responsibility — composition between domains belongs in a service, not in a controller.

## Module file rules

- `imports`: shared modules (PrismaModule, other feature modules) and external packages (JwtModule, PassportModule)
- `providers`: service + repository — repository is always internal, never exported
- `exports`: only the service
- `controllers`: declare here, not in providers

```ts
@Module({
  imports: [PrismaModule],
  controllers: [ModuleNameController],
  providers: [ModuleNameService, ModuleNameRepository],
  exports: [ModuleNameService],
})
export class ModuleNameModule {}
```

## Service rules

- Services receive the repository via constructor injection, never PrismaService directly. A service must never inject `PrismaService` and must never call `prisma.$transaction(...)`.
- Business logic lives in the service; database calls live in the repository.
- Services may import other modules' services (never their repositories).
- **All functions live inside the class.** Service files export only the class — no module-level helpers, arrow functions, mappers, or projection utilities. Transformations (raw row → API shape, DTO → entity, etc.) are methods on the service. Every public method is covered by a `describe` block in the matching `*.service.spec.ts`. The same applies to repositories.
- Do not `export type`/`export interface` from a service file. If a type is purely service-internal, declare it as a non-exported `type` in the service file. If a type needs to be shared with tests or other layers, put it in `models/`.
- Services that need environment variables inject `EnvService` from `core/config`. Never read `process.env` directly — the owning feature module adds `ConfigModule` to its `imports`. Enforce with ESLint `no-restricted-syntax`: direct `process.env.X` access outside the config module produces a lint error.

### Orchestration methods

The public service method (`create`, `handle`, `run`, …) should read top-to-bottom as a thin orchestrator. Extract every distinct concern into its own instance method:

- **Pure helpers** (no `await`, no exceptions): finders that return offending ids, computations, shape transforms.
- **Asserter helpers** that throw structured exceptions: pair each finder with an asserter (`assertNoDuplicateIds(ids)`, `assertAllRowsFound(uniqueIds, rows)`). Asserters take already-computed inputs and a message; they don't recompute.
- **Reusable scope-check asserters**: when the same "throw `BadRequestException` with these offending ids and this message" shape is reused for multiple checks, extract one asserter and call it from a private grouping method.
- **Args builders**: when constructing the input object for a repository call, extract a builder method that takes timing values as parameters so tests can pin them deterministically.
- **Response shapers**: own the wrapping in a single method that takes the array from the repository and returns the wrapped response.

Each helper must be individually unit-tested via `service.helperName(...)`. The orchestration method's tests then only assert end-to-end happy paths and error propagation, not the math/transform internals.

## Repository rules

- Receives PrismaService via constructor injection
- Each repository owns exactly **one table** — its methods touch only that table
- Each method maps to a single Prisma operation
- Never contains business logic — only query construction and field selection
- **Never use `$transaction`** — a transaction spanning multiple tables would put one repository in charge of writes to tables it does not own, breaking the one-table-per-repository boundary. Multi-step sequences belong in the service layer: split into separate repository methods and let the service call them in order.
- Never accept or expose `Prisma.TransactionClient`. Do not type method parameters as `tx?: Prisma.TransactionClient` and do not write `const client = tx ?? this.prisma`.
- Returns raw Prisma rows (the shape produced by the `select`). Projection / transformation into API-facing shapes happens in the service.
- All functions live inside the class. No module-level helpers in repository files.

### Atomicity without `$transaction`

Banning `$transaction` means a multi-step sequence has no automatic rollback if an intermediate step fails. Handle this as follows:

- **Validate in the service, before any write.** The service runs every check (existence, scope, duplicates, business invariants) via repository read methods and asserter helpers (see "Orchestration methods") so that by the time writes start, failure is exceptional — not a control-flow path.
- **Use Prisma nested writes when atomicity is genuinely required.** When the API contract requires that a parent row and its children succeed or fail as one unit, the repository that owns the **parent table** performs a single `create`/`update` with nested relation writes (`{ items: { create: [...] } }`). This is one Prisma operation owned by one repository — it does not violate the one-table-per-repository rule, and Prisma guarantees its atomicity internally.

```ts
// ✅ one operation on the parent repository — atomic via nested write
createWithItems(args: CreateOrderArgs): Promise<OrderWithItems> {
  return this.prisma.order.create({
    data: {
      /* order fields */
      items: { create: args.items },
    },
    include: orderWithItemsInclude,
  });
}
```

- **When nested writes cannot express the sequence** (e.g. writes to unrelated tables), the service calls each repository method in order, with all validation done upfront. Do not reach for `$transaction` to paper over missing validation.

## Models and DTOs

- `models/` holds Zod schemas and uses `z.infer<>` for types
- `models/` may also hold **non-Zod staging types** that span layers — e.g. a type combining a Zod-inferred input with a Prisma-payload type and computed totals. When such a type would otherwise be exported from a service file, move it to `models/` so the service stays class-only. Importing a Prisma payload type from `repository/` into `models/` is acceptable for these staging types.
- `dto/` holds request/response shape definitions validated by ZodValidationPipe
- Avoid duplicating type definitions — infer from Zod schemas where possible
- Repository-internal types (Prisma `*GetPayload` aliases, `*Include` constants, write-input shapes for repo method args) live alongside the repository in `repository/<feature>.repository.ts`, not in `models/`

### No inline response/projection shapes

**Non-trivial response and projection shapes must live as named types in `models/`** (or in shared models for cross-module generics). Controllers, services, and repositories import the named type — they do not redeclare it inline.

A shape is "non-trivial" if any of the following is true:
- It has more than two fields
- It contains a nested object literal
- It contains a union on a key that represents a domain concept (not a simple ack like `deleted: number`)
- It is returned by more than one method or consumed by more than one file

Rules:

- **One source of truth.** Every non-trivial shape is declared in exactly one `models/*.model.ts` file and exported under a named type. Inline duplicates drift silently — "I had to update the type in two places" is the smell.
- **Pagination envelopes use the shared generic.** The recurring `{ data: T[]; nextCursor: string | null }` shape is `CursorPage<T>` (or `Paginated<T>`) declared once in `common/pagination/models/page.model.ts`. Module-specific list types compose it, never redeclare it. Cursor codec helpers (`encodeCursor` / `decodeCursor`) live in `common/pagination/cursor.ts` — never reimplement per feature.
- **Internal (Date-typed) vs external (string-typed) shapes are distinct types** when projection happens at a service boundary. Suffix the internal shape `*Raw` (with `Date`) and the external one with the plain noun (with ISO `string`). The service converts at the boundary; both types live in the same `models/<feature>.model.ts`.
- **Trivial returns stay inline.** `Promise<void>`, `Promise<{ deleted: number }>`, `Promise<{ id: string } | null>` and similar single-field acks do not need a named type — extracting them is churn without de-duplication benefit.
- **Hook contracts and component prop interfaces are not models.** Models hold domain data shapes. React hook return types and component props stay co-located with the hook/component (same rule on the web side, see `nextjs-architecture.md`).

### Inline-type smells (catch in review)

**1. `export type`/`export interface` from a service file** — drop `export` if service-internal; move to `models/` if shared with any other layer (controller, another service, integration test).

```ts
// ❌ — services/users.service.ts
export type ListPaginatedResponse = { data: User[]; nextCursor: string | null };

// ✅ — models/users.model.ts (or inferred from a Zod schema there)
export type UsersPage = CursorPage<User>;
```

**2. Inline type that duplicates an existing Zod schema** — derive via `z.infer<>` instead. Inline duplicates drift silently when the schema changes.

```ts
// ❌
type TokenPair = { accessToken: string; refreshToken: string };

// ✅ — the schema already exists in models/
type TokenPair = z.infer<typeof tokenPairResponseSchema>;
```

**3. `Parameters<typeof repo.method>[0]` to reach into a repository signature** — import the named write-input type the repository exports. `Parameters<>` obfuscates the contract and breaks jump-to-definition.

```ts
// ❌
const rows: Parameters<typeof this.repository.create>[0][] = [];

// ✅ — repository/<feature>.repository.ts exports the named type
import { CreateRow } from '../repository/feature.repository';
const rows: CreateRow[] = [];
```

**4. Repeated pagination envelopes inline** — declare once per feature in `models/` composing the shared `CursorPage<T>`; helpers then have a named return type, not an anonymous object literal.

```ts
// ❌
private buildPage(rows: Member[]): { data: Member[]; nextCursor: string | null } { /* ... */ }

// ✅ — models/<feature>.model.ts: `export type MembersPage = CursorPage<Member>`
private buildPage(rows: Member[]): MembersPage { /* ... */ }
```

**5. Anonymous Prisma-entity subsets in helper signatures** — tie the shape to the canonical Prisma type via `Pick<Entity, 'field1' | 'field2'>` so a schema rename breaks at compile time. For shapes reused across helpers, promote to a named alias in `models/`.

```ts
// ❌
private assertRolesAllowed(org: { type: OrgType; ownerId: string | null }, roles: Role[]): void {}

// ✅
private assertRolesAllowed(org: Pick<Org, 'type' | 'ownerId'>, roles: Role[]): void {}
```

**6. Cross-module repository injection** — services import other modules' **services**, never their **repositories**. Injecting another module's repository couples two modules' internal storage layers and bypasses any business logic the owning service applies. A module exports only its service; reaching past that export is a layering violation regardless of TypeScript visibility.

```ts
// ❌
constructor(private readonly orgsRepository: OrgsRepository) {}

// ✅
constructor(private readonly orgsService: OrgsService) {}
```

**When you spot duplication during a fix:** if you are touching a controller method and notice the same inline shape exists in the service it delegates to, extract the type to `models/` in the same change — do not perpetuate the duplication because the immediate fix is smaller. Drift cost compounds with every test suite that compiles against the inline annotation.

## Shared infrastructure

Cross-feature primitives live under `apps/api/src/common/<concern>/`:

- `common/prisma/` — `PrismaModule`, `PrismaService`
- `common/filters/` — `PrismaExceptionFilter`, `HttpExceptionFilter`
- `common/auth/models/` — shared auth types (token-pair schema, JWT payload shape)
- `common/pagination/` — `CursorPage<T>` envelope and `encodeCursor`/`decodeCursor`

Promote to `common/` only when a second feature genuinely needs the same primitive. Don't speculatively extract.
