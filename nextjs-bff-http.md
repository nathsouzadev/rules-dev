# Next.js App — HTTP client, BFF, store & middleware

## HTTP client

The custom fetch wrapper lives at `lib/http-client.ts` and exports `bff(path, options?)` plus (when the cache layer is present) `invalidate(pattern)`. Use it for authenticated calls from client components:

- **Strict `/api/*` enforcement**: `bff()` throws `http-client: only BFF paths (/api/*) are allowed` for any path that does not start with `/api/`. There is no fallback to a backend URL.
- Automatically attaches `Authorization: Bearer {token}` from the Zustand store.
- Intercepts `401` responses, calls `/api/auth/refresh`, then retries the original request.
- Queues concurrent requests during token refresh to prevent multiple refresh calls.
- Sets `credentials: 'include'`.

Browser code never calls the backend API directly. Three consequences:

1. **`bff()` is the only client-side path to authenticated endpoints.** Public BFF routes (login) may use plain `fetch('/api/...')` since they do not need an access token. Any new authenticated call from a feature component must go through `bff()` — inline `fetch()` skips the refresh handshake, the strict `/api/*` guard, and the cache layer.
2. **The browser bundle must not know the backend URL.** `clientEnv` does not export `NEXT_PUBLIC_API_URL`; only `serverEnv.API_URL` (used by BFF routes) exists. Any new client-readable env var must be added to `client-env.ts`'s Zod schema and consumed via `clientEnv`.
3. **`bff()` owns the in-memory GET cache** (when implemented). Hooks do not maintain their own response caches or dedup layers — they call `bff()` and let the wrapper deduplicate.

### Cache, TTL, and coalescing (recommended pattern)

`bff()` ships with a module-local cache for `GET` responses:

```ts
type CacheMode = 'default' | 'no-store' | 'reload';

interface BffOptions extends RequestInit {
  cache?: CacheMode;  // default for GET; forced 'no-store' for non-GET
  ttl?: number;       // ms; defaults to 30_000
}
```

Rules:

- **Cache key** is `${method}:${path}` — only `GET` is ever cached.
- **Cache hit within TTL** returns a cloned `Response` without invoking `fetch`. TTL defaults to 30s; override per-call when freshness requirements differ.
- **Request coalescing** — if a request for the same key is in flight, concurrent callers (React StrictMode double-mount, adjacent components mounting at the same time, modal reopen) await the same `Promise<Response>` and each receive a fresh clone. Hooks do not need their own dedup layer.
- **`cache: 'no-store'`** never reads from cache and never writes to it. Forced for any non-GET, regardless of caller.
- **`cache: 'reload'`** ignores the existing entry, fetches, and writes the new entry — use only when the mutation response does not carry the canonical entity shape and a refetch is unavoidable.
- **`invalidate(pattern)`** removes matching entries (substring match for `string`, `.test()` for `RegExp`). Mutation hooks call this to evict caches owned by *other* hooks.
- **Logout and refresh failure flush the cache** — `clearToken()` invokes `invalidate(/.*/)`, and the 401 → refresh-failure path inside `bff()` clears cache before redirecting to `/login`. Hooks do not have to do this themselves.

What this means for hook authors:

- Do not implement per-hook response caches, ad-hoc debouncing of duplicate fetches, or `if (!fetchedOnce.current) return` guards. The wrapper handles it.
- After a mutation, **hydrate local state from the mutation response** (see `nextjs-data-fetching.md`). Use `invalidate()` to evict downstream caches owned by other hooks instead of calling their `refetch()`.

### Mocking in tests

When mocking `bff` in tests, the import path and keys are `'@/lib/http-client'`:

```ts
jest.mock('@/lib/http-client', () => ({
  bff: (...args: unknown[]) => mockBff(...args),
  invalidate: (...args: unknown[]) => mockInvalidate(...args),
}));
```

## BFF (API routes)

API routes live at `app/api/`. They act as a thin proxy between the browser and the backend.

Rules:
- Forward requests to `serverEnv.API_URL` (never hardcode the backend URL)
- Set httpOnly cookies (`refreshToken`, `userRole`) — never expose these to client JS
- Return `access_token` in the response body for the client to store in Zustand
- Decode JWT with `btoa`/`atob` to extract claims (e.g. `role`) without a JWT library
- Forward error status and body from the backend unchanged
- Catch network failures and return a `500`

```ts
// app/api/auth/login/route.ts pattern
import { serverEnv } from '@/config/server-env';

export async function POST(request: Request) {
  const body = await request.json();
  const res = await fetch(`${serverEnv.API_URL}/auth/login`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(body),
  });

  const data = await res.json();
  if (!res.ok) return NextResponse.json(data, { status: res.status });

  const response = NextResponse.json({ access_token: data.access_token });
  response.cookies.set('refreshToken', data.refresh_token, {
    httpOnly: true,
    maxAge: 60 * 60 * 24 * 7,
    sameSite: 'strict',
    secure: serverEnv.isProd,
  });
  return response;
}
```

### Env access

Never reference `process.env` outside `src/config/server-env.ts` or `src/config/client-env.ts`. Server-only code (BFF routes, middleware, server components) imports `serverEnv`; browser code imports `clientEnv`. Both modules validate with Zod and crash fast on missing/malformed values. The ESLint rule `no-restricted-syntax` enforces this — adding a new `process.env.X` reference outside the two config files produces a lint error.

## Store

Auth state is managed with Zustand + `persist` middleware (`store/auth.store.ts`):
- Stores `accessToken`, `userId`, `role`
- `setToken(token)` parses the JWT to extract claims
- `clearToken()` wipes state on logout (and flushes the `bff()` cache when present)
- Persisted to `localStorage` under key `auth-storage`

Access in components via `useAuthStore(selector)`. Access outside React (e.g. http-client) via `useAuthStore.getState()`.

## Middleware

`middleware.ts` runs on every request to protected routes:
- Checks for `refreshToken` cookie to determine session presence
- Reads `userRole` cookie for role-based redirects
- Redirects unauthenticated users to `/login`
- Redirects logged-in users away from `/login`
- Restricts role-gated routes to the matching role
