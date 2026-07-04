# Unit Tests (API)

## File location

Unit tests live alongside the file they test:
- `module-name.service.spec.ts` lives next to `module-name.service.ts` inside the module's `services/` folder
- `module-name.repository.spec.ts` next to `module-name.repository.ts`

Integration/E2E tests live in `apps/api/test/<module-name>/` and use the full `AppModule` (see `integration-tests.md`).

## Service test structure

```ts
import { randomUUID } from 'crypto';
import { Test } from '@nestjs/testing';
import { ModuleNameService } from './module-name.service';
import { ModuleNameRepository } from './repository/module-name.repository';

const repositoryMock = {
  findById: jest.fn(),
  create: jest.fn(),
};

describe('ModuleNameService', () => {
  let service: ModuleNameService;

  beforeEach(async () => {
    jest.clearAllMocks();
    const module = await Test.createTestingModule({
      providers: [
        ModuleNameService,
        { provide: ModuleNameRepository, useValue: repositoryMock },
      ],
    }).compile();

    service = module.get(ModuleNameService);
  });

  describe('methodName', () => {
    it('should ...', async () => {
      const id = randomUUID();
      repositoryMock.findById.mockResolvedValue({ id });
      const result = await service.methodName(id);
      expect(repositoryMock.findById).toHaveBeenCalledWith(id);
      expect(result).toMatchObject({ id });
    });
  });
});
```

## Repository test structure

```ts
import { Test } from '@nestjs/testing';
import { PrismaService } from '@/common/prisma/prisma.service';
import { ModuleNameRepository } from './module-name.repository';

const prismaMock = {
  modelName: {
    findMany: jest.fn(),
    findUnique: jest.fn(),
    create: jest.fn(),
  },
};

describe('ModuleNameRepository', () => {
  let repository: ModuleNameRepository;

  beforeEach(async () => {
    jest.clearAllMocks();
    const module = await Test.createTestingModule({
      providers: [
        ModuleNameRepository,
        { provide: PrismaService, useValue: prismaMock },
      ],
    }).compile();

    repository = module.get(ModuleNameRepository);
  });

  describe('methodName', () => {
    it('should call prisma with correct params', async () => {
      prismaMock.modelName.findMany.mockResolvedValue([]);
      await repository.methodName();
      expect(prismaMock.modelName.findMany).toHaveBeenCalledWith(
        expect.objectContaining({ orderBy: expect.any(Object) }),
      );
    });
  });
});
```

## ID values

Generate every id used in a test (entity ids, foreign keys, JWT `sub`, request params that the production code treats as a UUID) with `randomUUID()` from the Node `crypto` module:

```ts
import { randomUUID } from 'crypto';

it('should ...', async () => {
  const userId = randomUUID();
  const orgId = randomUUID();
  // ...
});
```

- Never hardcode UUID literals (`'00000000-0000-0000-0000-000000000001'`) or fake-id strings (`'u1'`, `'org-1'`, `'e-1'`).
- When the same id must appear in multiple places within one test (e.g. the param the guard reads and the row the mock returns), bind it to a `const` once and reuse.
- When several tests in a file share an id (helper-context ids, suite-wide constants), declare module-level `const FOO_ID = randomUUID();` instead of repeating literals.

Non-id strings (emails, slugs, names, hashes) stay as plain literals — the rule is specifically about ids.

## Assertion conventions

### Validate objects with `toMatchObject`, not field-by-field

Prefer one `toMatchObject` over multiple property assertions on the same object:

```ts
// ❌ fragmented
expect(result.data).toHaveLength(1);
expect(result.data[0].id).toBe(id);
expect(result.data[0].name).toBe('Foo');
expect(result.nextCursor).toBeNull();

// ✅ consolidated
expect(result).toMatchObject({
  data: [{ id, name: 'Foo' }],
  nextCursor: null,
});
```

This also replaces `.map()` round-trips:

```ts
// ❌
const ids = result.data.map((d) => d.id);
expect(ids).toEqual([a.id, b.id]);

// ✅
expect(result).toMatchObject({ data: [{ id: a.id }, { id: b.id }] });
```

For unordered arrays use `expect.arrayContaining([expect.objectContaining({ ... })])`.

For repository tests, capture the prisma call once and assert with `toMatchObject` instead of `toHaveBeenCalledWith(expect.objectContaining(...))` followed by separate `expect(call.X).toBe(...)` lines:

```ts
const call = prismaMock.entity.findMany.mock.calls[0][0];
expect(call).toMatchObject({
  where: { orgId, isActive: true },
  orderBy: { id: 'asc' },
  take: 11,
});
```

### Don't write redundant assertions

Jest's `toMatchObject` enforces array length when matched against an array literal (`data: [{...}, {...}]` requires exactly two elements). So:

```ts
// ❌ toHaveLength is redundant — toMatchObject already enforced length 2
expect(result).toMatchObject({ data: [{ id: a }, { id: b }] });
expect(result.data).toHaveLength(2);

// ✅
expect(result).toMatchObject({ data: [{ id: a }, { id: b }] });
```

Likewise drop `expect(x).toBeDefined()` when the next line dereferences `x` or matches its shape.

**Exception**: keep `toHaveLength` when paired with `expect.arrayContaining(...)` — `arrayContaining` doesn't enforce length, so both assertions remain meaningful.

## Mocking rules

| Target | Approach |
|--------|----------|
| Repositories and services | `useValue: { method: jest.fn() }` in providers array |
| External npm packages (e.g. bcrypt) | `jest.mock('package-name')` at top of file |
| Framework classes (Reflector, etc.) | `useValue` with object literal |
| PrismaService | Object literal with nested `jest.fn()` per model+method |

- Always call `jest.clearAllMocks()` in `beforeEach`, not `afterEach`
- Never import the real implementation of a dependency in a unit test — always mock it
- Do not use `jest.spyOn` on the class under test; test the public API

## Naming conventions

- `describe` blocks: class name at the top level, method name for nested groups
- `it` blocks: always start with `'should '`
- Test data variables: use plain objects with only the fields needed for the assertion
