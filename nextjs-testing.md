# Next.js App — Unit tests

## Component tests (`tests/unit/components/`)

Use React Testing Library. Mock all external dependencies at the top of the file.

```tsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import { MyComponent } from '@/components/my-component';

jest.mock('next/navigation', () => ({ useRouter: jest.fn() }));
jest.mock('@/store/auth.store', () => ({
  useAuthStore: jest.fn((cb) => cb({ setToken: jest.fn() })),
}));

const mockPush = jest.fn();

beforeEach(() => {
  jest.clearAllMocks();
  (useRouter as jest.Mock).mockReturnValue({ push: mockPush });
});

describe('MyComponent', () => {
  it('should render ...', () => {
    render(<MyComponent />);
    expect(screen.getByRole('button', { name: /submit/i })).toBeInTheDocument();
  });

  it('should call fetch and redirect on success', async () => {
    global.fetch = jest.fn().mockResolvedValue({
      ok: true,
      json: async () => ({ access_token: 'token' }),
    });

    render(<MyComponent />);
    fireEvent.click(screen.getByRole('button', { name: /submit/i }));

    await waitFor(() => expect(mockPush).toHaveBeenCalledWith('/dashboard'));
  });

  it('should show error message on failure', async () => {
    global.fetch = jest.fn().mockResolvedValue({
      ok: false,
      json: async () => ({ message: 'Unauthorized' }),
    });

    render(<MyComponent />);
    fireEvent.click(screen.getByRole('button', { name: /submit/i }));

    await waitFor(() =>
      expect(screen.getByRole('alert')).toHaveTextContent(/error message/i),
    );
  });
});
```

## BFF route tests (`tests/unit/app/api/`)

Add `@jest-environment node` at the top. Import and call the exported handler directly.

Mock `@/config/server-env` at the module level so the route handler never touches real env vars:

```ts
/**
 * @jest-environment node
 */
import { POST } from '@/app/api/auth/login/route';

jest.mock('@/config/server-env', () => ({
  serverEnv: { API_URL: 'http://localhost:3001', isProd: false },
}));

function makeJwt(payload: object) {
  return `header.${btoa(JSON.stringify(payload))}.sig`;
}

describe('POST /api/auth/login', () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });

  it('should return access_token and set cookies on success', async () => {
    const accessToken = makeJwt({ sub: 'user-1', role: 'admin' });
    global.fetch = jest.fn().mockResolvedValue({
      ok: true,
      status: 200,
      json: jest.fn().mockResolvedValue({ access_token: accessToken, refresh_token: 'r-xyz' }),
    });

    const request = new Request('http://localhost/api/auth/login', {
      method: 'POST',
      body: JSON.stringify({ email: 'test@example.com', password: 'password123' }),
      headers: { 'Content-Type': 'application/json' },
    });

    const response = await POST(request);
    const body = await response.json();

    expect(response.status).toBe(200);
    expect(body).toMatchObject({ access_token: accessToken });
    expect(response.cookies.get('refreshToken')).toMatchObject({ value: 'r-xyz' });
    expect(response.cookies.get('userRole')).toMatchObject({ value: 'admin' });
  });

  it('should forward error status from backend', async () => {
    global.fetch = jest.fn().mockResolvedValue({
      ok: false,
      status: 401,
      json: jest.fn().mockResolvedValue({ message: 'Invalid credentials' }),
    });

    const request = new Request('http://localhost/api/auth/login', {
      method: 'POST',
      body: JSON.stringify({ email: 'x@x.com', password: 'wrong' }),
      headers: { 'Content-Type': 'application/json' },
    });

    const response = await POST(request);
    const body = await response.json();

    expect(response.status).toBe(401);
    expect(body).toMatchObject({ message: 'Invalid credentials' });
  });
});
```

## Mocking rules

| Target | Approach |
|--------|----------|
| `next/navigation` | `jest.mock('next/navigation', () => ({ useRouter: jest.fn() }))` |
| Zustand store | `jest.mock('@/store/auth.store', () => ({ useAuthStore: jest.fn((cb) => cb({ ... })) }))` |
| `fetch` | `global.fetch = jest.fn().mockResolvedValue({ ok: true, json: async () => data })` |
| `bff` / `invalidate` | `jest.mock('@/lib/http-client', () => ({ bff: (...a) => mockBff(...a), invalidate: (...a) => mockInvalidate(...a) }))` |
| Server env (`API_URL`, `isProd`) | `jest.mock('@/config/server-env', () => ({ serverEnv: { API_URL: 'http://localhost:3001', isProd: false } }))` at module level — never set `process.env` directly in tests |

- Always call `jest.clearAllMocks()` in `beforeEach`
- Use `screen.getByRole` over `getByTestId` — prefer accessible queries
- Use `waitFor` for async assertions after user events
- Use `toMatchObject` for response body and cookie assertions — only assert the fields relevant to the test, not every property

## Test structure: no branching in tests, helpers, or mocks

Tests, test helpers, and mocks must be straight-line code. Do not use `if`/`else`, `switch`, or branching ternaries inside a test body, a helper, or a mock implementation.

Branching turns the test into a mini-program — readers have to mentally execute paths to know what is being asserted, and a shared mock that branches on input becomes a second source of truth competing with the production code.

How to apply:

- **Mocks that vary per test:** write the mock in the test (or use `mockResolvedValueOnce` / `mockReturnValueOnce` per `it`). Do not write one shared mock that branches on its arguments.
- **Helpers / fixtures:** no "mode" or "shape" flags. If two tests need different shapes, write two helpers (`makeOwnerUser()`, `makeMemberUser()`) — not one `makeUser({ role })` whose body branches.
- **Test bodies:** no `if (condition) expect(...)`. Each `it` asserts the one path it was written for; cover other paths in their own `it`.

```ts
// ❌ branching mock — what does this test actually assert?
jest.mock('@/lib/http-client', () => ({
  bff: jest.fn(async (path) => {
    if (path.includes('/professionals')) return { ok: true, json: async () => ({ data: [] }) };
    if (path.includes('/services')) return { ok: false, status: 500 };
    return { ok: true, json: async () => ({}) };
  }),
}));

// ✅ direct, per-test mocks
const mockBff = jest.fn();
jest.mock('@/lib/http-client', () => ({ bff: (...args: unknown[]) => mockBff(...args) }));

it('should render professionals', async () => {
  mockBff.mockResolvedValueOnce({ ok: true, json: async () => ({ data: [] }) });
  // ...
});

it('should show error on 500', async () => {
  mockBff.mockResolvedValueOnce({ ok: false, status: 500 });
  // ...
});
```

```ts
// ❌ helper with a flag that branches
function makeUser(role: 'OWNER' | 'MEMBER') {
  return role === 'OWNER'
    ? { id: 'u1', role, membershipId: null }
    : { id: 'u1', role, membershipId: 'm1' };
}

// ✅ one helper per shape
function makeOwnerUser() {
  return { id: randomUUID(), role: 'OWNER' as const, membershipId: null };
}
function makeMemberUser() {
  return { id: randomUUID(), role: 'MEMBER' as const, membershipId: randomUUID() };
}
```

## ID values

Generate every id used in a frontend test (entity ids, JWT `sub`, props that the component treats as a UUID) with `randomUUID()` from the Node `crypto` module:

```ts
import { randomUUID } from 'crypto';

it('should pass orgId to the hook', () => {
  const orgId = randomUUID();
  render(<ListPage orgId={orgId} />);
  expect(mockUseList).toHaveBeenCalledWith({ orgId });
});
```

- Never hardcode UUID literals or fake-id strings (`'u1'`, `'m-1'`) in tests, helpers, or mock fixtures.
- When the same id must appear in multiple places within one test, bind it to a `const` once and reuse.
- When several tests in a file share an id, declare a module-level `const FOO_ID = randomUUID();` instead of repeating literals.

Non-id strings (emails, slugs, names, role labels) stay as plain literals — the rule is specifically about ids.

## Hook ↔ spec pairing (commit-level enforcement)

Every new `apps/<app>/src/hooks/use-<feature>.ts` MUST be committed together with its sibling `apps/<app>/tests/unit/hooks/use-<feature>.spec.ts`. Same commit — not "in the same PR", not "before merge", not "in a follow-up".

The rule exists because untested hooks ship to main inside larger PRs and pile up coverage debt that compounds across features — audits in both source projects found new-hook-without-spec to be the most frequent coverage gap.

**Recommended enforcement:** a `.husky/pre-commit` hook — if any `apps/<app>/src/hooks/use-*.ts` is staged with status `A` (added) and the corresponding spec is NOT staged in the same commit, reject the commit. `git commit --no-verify` is for legitimate WIP only; automated dev agents must never use it. Until automation lands, enforce in code review.

The pairing rule applies only to the **hook layer** (per the test-isolation table in `nextjs-architecture.md`). Extend to lib/component layers only if their coverage gap shows up in audits.
