# Integration Tests (API)

Integration tests hit a real database and cover the full HTTP request/response cycle via the full `AppModule`.

## File location

```
apps/api/test/
├── aux/
│   ├── app.setup.ts     # app factory
│   └── seed.ts          # seed and cleanup helpers
├── auth/
│   └── login.spec.ts
└── <module>/
    └── <verb>-<resource>.spec.ts
```

Name test files after the HTTP operation: `post-sessions.spec.ts`, `get-customers.spec.ts`, `delete-users.spec.ts`.

## App setup

Always use `createApp()` from `../aux/app.setup`. Never instantiate `AppModule` directly in a test file.

```ts
import { createApp } from '../aux/app.setup';

let app: INestApplication;
let prisma: PrismaService;
let jwtService: JwtService;

beforeAll(async () => {
  ({ app, prisma, jwtService } = await createApp());
});

afterAll(async () => {
  await app.close();
});
```

`createApp()` loads `.env`, overrides JWT secrets with test values, and applies the same global pipes/filters as production (`ZodValidationPipe`, `PrismaExceptionFilter`, `HttpExceptionFilter`).

## Database cleanup

Delete in FK-dependency order. Clean both `beforeEach` and `afterEach` so each test starts and ends with an empty database:

```ts
beforeEach(async () => {
  await prisma.childEntity.deleteMany();
  await prisma.parentEntity.deleteMany();
  await prisma.user.deleteMany();
});

afterEach(async () => {
  await prisma.childEntity.deleteMany();
  await prisma.parentEntity.deleteMany();
  await prisma.user.deleteMany();
});
```

Use `cleanDatabase(prisma)` from `seed.ts` only when it already covers all needed tables. If the test involves tables not included in `cleanDatabase`, delete explicitly.

## Seeding test data

Use helpers from `../aux/seed.ts`. Pass only the fields relevant to the test; rely on defaults for the rest:

```ts
import { seedTestUser, seedTestRelation } from '../aux/seed';

const owner = await seedTestUser(prisma, { role: Role.owner, email: 'owner@example.com' });
const member = await seedTestUser(prisma, { role: Role.member, email: 'member@example.com' });
const relation = await seedTestRelation(prisma, {
  owner_id: owner.id,
  member_id: member.id,
});
```

## Token generation

Define a `makeToken` helper inside the `describe` block, not globally:

```ts
const makeToken = (role: Role, userId?: string) =>
  jwtService.sign(
    { sub: userId ?? randomUUID(), email: 'user@example.com', role },
    { secret: process.env.JWT_ACCESS_SECRET, expiresIn: '15m' },
  );
```

Pass a real `userId` when the endpoint uses the authenticated user's identity (e.g. ownership checks). Use `randomUUID()` when the user identity doesn't matter for the test.

## HTTP requests

Use `supertest` with `request(app.getHttpServer())`:

```ts
import request from 'supertest';

const response = await request(app.getHttpServer())
  .post('/sessions')
  .set('Authorization', `Bearer ${token}`)
  .send({ relation_id: relation.id, started_at: '2027-01-01T10:00:00.000Z' })
  .expect(201);

expect(response.body).toMatchObject({
  id: expect.any(String),
  relation_id: relation.id,
  status: 'scheduled',
});
```

Chain `.expect(statusCode)` directly on the request to assert HTTP status. Use `toMatchObject` for body assertions — only assert the fields relevant to the test.

## Assertion conventions

Same rules as unit tests (see [unit-tests.md → Assertion conventions](./unit-tests.md#assertion-conventions)). Highlights:

- **Assert the whole returned object in a single `expect(obj).toMatchObject({ ... })`** — never break one response object into property-by-property `expect(obj.a).toBe(...)` lines. The matched literal IS the documentation of the response shape: a reader sees the entire expected object at a glance instead of reconstructing it from scattered assertions. This applies to every endpoint response (the response body, `body.data[i]`, any row), not just paginated envelopes.

```ts
// ❌ property-by-property — the shape is scattered, length/round-trips are noise
const row = body.data[0];
expect(row.kind).toBe('persisted');
expect(row.subtotal).toBe(10000);
expect(row.legs).toHaveLength(2);
const subtotals = row.legs.map((l) => l.subtotal);
expect(subtotals).toEqual(expect.arrayContaining([6000, 4000]));

// ✅ one object literal — the full expected shape is visible in one place
const row = body.data[0];
expect(row).toMatchObject({
  kind: 'persisted',
  subtotal: 10000,
  legs: expect.arrayContaining([
    expect.objectContaining({ subtotal: 6000 }),
    expect.objectContaining({ subtotal: 4000 }),
  ]),
});
expect(row.legs).toHaveLength(2); // arrayContaining doesn't pin length — keep this one
```

- Nested fixed-shape arrays go inline as array literals (`legs: [{ paid: true }]`) — a single-element literal both asserts the element and pins `length === 1`, so no separate `toHaveLength`. Use `expect.arrayContaining([...])` only for **unordered** matches, and then keep a `toHaveLength`.
- One `toMatchObject({ data: [{...}], nextCursor: ... })` over multiple `expect(body.data[0].x).toBe(...)` lines, and over `.map((d) => d.x)` round-trips.
- Drop `expect(body.data).toHaveLength(N)` when an immediately-preceding `toMatchObject` already pinned `data` to an N-element array literal.

## ID values

Real entity ids come from seed helpers — use `entity.id` for those, never re-generate. When you need an id that does not correspond to a seeded row (e.g. a JWT `sub` whose user does not exist, a 404 path param, a `cursor` value), generate it with `randomUUID()`. Never hardcode UUID literals or fake-id strings.

## What to cover per endpoint

Every endpoint needs tests for:

1. Happy path — correct input, expected status and response shape
2. Auth — `401` when no token is provided
3. Validation — `400` for each required field missing or malformed (invalid UUID, bad datetime, etc.)
4. Not found — `404` when a referenced resource does not exist
5. Authorization — `403` when a role without permission attempts the action (if role-guarded)

## What NOT to do

- Do not mock services or repositories in integration tests — the point is to test the real stack
- Do not share app state between `describe` blocks in the same file; create a fresh app per `describe` if needed
- Do not use `jest.fn()` or `jest.mock()` in integration test files
- Do not use ISO timestamps that are in the past relative to any expiry logic — prefer future dates
