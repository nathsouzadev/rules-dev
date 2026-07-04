# Next.js App — Data fetching: hooks, mutations & effects

## Per-feature hooks

When a `'use client'` page does any async work (BFF call via `fetch('/api/...')`, the `lib/http-client.ts` wrapper, a Zustand selector for non-trivial state, or any data-derived calculation that isn't a one-line render expression), the fetch + state + derived calcs live in a per-feature hook at `apps/<app>/src/hooks/use-<feature>.ts`. The `page.tsx` becomes **pure composition**: it imports the hook, the shells, and the feature components, and renders them.

What goes in the hook:
- Calls to `/api/...` BFF routes (or `lib/http-client.ts` for authenticated XHRs)
- React state for the feature (`useState`, `useReducer`, debounced inputs, pagination cursors)
- Reads from `useAuthStore` / `useCurrentUser`
- Derived calculations (totals, counts, formatted labels)
- Feature-local maps that are part of the data model (status → label, status → tone) — **unless** they are the responsibility of a single row component, in which case they live next to that component

What does NOT go in the hook:
- JSX
- Layout decisions (grid templates, padding, gaps) — that's a shell's job
- Imports from `@org/ui` — the hook returns plain data, not React nodes

The rule applies as soon as **any** async or non-trivial state appears in the page. A page that renders only mock-data constants from a sibling file may keep its derived expressions inline; the moment it reads `useCurrentUser` or fetches anything, extract a hook.

See `nextjs-architecture.md` for the full component / hook / lib separation, including where transforms and formatters belong.

## Mutations hydrate from response

When a hook exposes a mutation (`createX`, `endX`, …), the success path **hydrates local state from the mutation's response body**. It does not call `refetch()` to re-pull the list.

```ts
const createItem = async (input: CreateItemInput) => {
  const res = await bff('/api/items', { method: 'POST', body: JSON.stringify(input) });
  if (!res.ok) throw await res.json();
  const created: Item = await res.json();
  setItems(prev => [created, ...prev]);
  invalidate('/api/related-list');   // if the bff() cache layer exists
  return created;
};

const endItem = async (id: string) => {
  const res = await bff(`/api/items/${id}/end`, { method: 'PATCH' });
  if (!res.ok) throw await res.json();
  const updated: Item = await res.json();
  setItems(prev => prev.map(i => (i.id === updated.id ? updated : i)));
  return updated;
};
```

Rules:

1. **Insert / update / delete** the affected row locally using the mutation response. The API must return the persisted entity in its canonical shape for this to work — if it doesn't, fix the API rather than fall back to a follow-up GET.
2. **Downstream caches owned by other hooks**: if the `bff()` wrapper has a cache layer, call `invalidate(pattern)` to evict them — the next consumer of that cache key refetches naturally. Without a cache layer, the next mount refetches naturally. Either way, the mutating hook does not orchestrate other hooks' refetches.
3. **Do not call `refetch()` from a mutation success path.** Auto-refetching after every write produces the "1 mutation = 2 requests" pattern.
4. **`refetch` stays exported as a stable callback** for manual retry, focus refresh, or pull-to-refresh — it is just not wired into mutation flows.
5. **Test the contract:** every mutation test asserts "1 mutation = 1 request" (POST/PATCH only, no follow-up GET).

The only carve-out is when the mutation response genuinely cannot carry the canonical shape (rare; usually an API gap). Prefer fixing the API; if impossible, use `bff(listPath, { cache: 'reload' })` to force a single canonical fetch — never an unconditional `refetch()` that re-fires dependent effects.

## Avoiding duplicated client-side requests

The patterns below keep mount-time fetch counts flat as new features land.

### Rule A — Share cross-cutting client data via a route-group provider

When the same client-side data is consumed by 3+ components/hooks inside a route group (e.g. the current user across page + header + sidebar + per-feature hooks), it lives in a **Context Provider mounted in the route-group layout**, never in a per-component hook that refetches.

- The provider is the only `'use client'` boundary that calls the underlying fetch hook.
- Consumers read via a `useXxxContext()` hook that throws when used outside the provider — that throw is the contract that proves the layout is mounted.
- Forbidden: importing `useCurrentUser()` (or any fetch hook) in more than one component per render tree. The second call is a duplicate request.

### Rule B — Don't duplicate fetch hooks against the same endpoint

If two hooks fetch the same endpoint with the same filters in the same feature, consolidate. Pick the canonical hook, delete the duplicate, and route the second consumer either through the canonical hook or through a route-level provider.

### Rule C — Fetch eagerly only what mount renders

A page mount fetches only the data that mount actually renders. Data behind an interaction gate (a modal that may never open, a drawer, a dropdown) is fetched on first interaction, not on mount.

- Pattern: a "picker options" hook exposes `loadOptions()` (or equivalent) and an internal cache. The component calls it inside `onClick` / `onOpen`, never inside a top-level `useEffect`.
- The first call hits the network; subsequent opens in the same session read from cache.
- Forbidden: `useEffect(() => fetchAll(), [])` inside a hook whose data lives behind a closed modal.

### Verifying mount cost

When adding a new page or hook, count the fetches a fresh mount triggers. The target shape for a dashboard route is:

1. one fetch via the route-group provider (current user, if not already cached);
2. one fetch for the page's primary list/aggregate;
3. zero fetches for data gated behind closed modals/drawers.

If your number is higher, find the duplication or the eager-fetch-behind-a-gate and fix it before shipping.

## Effect dependencies and trigger grouping

A `useEffect` runs every time one of its dependencies changes — so grouping unrelated fetches under a single effect causes them to re-fire on the wrong trigger. Two patterns to follow:

**Split effects by trigger, not by destination.** Stable auxiliary data (lookup lists, dropdown sources) belongs in its own effect that runs on mount (and on the stable identity that scopes it — `orgId`, `userId`, etc.). Paginated or filtered data belongs in a separate effect keyed on the cursor / filter / search primitives.

```ts
// ❌ one effect — paginating the list re-fires the stable lookup fetches
useEffect(() => {
  void Promise.all([fetchList(currentCursor), fetchLookupA(), fetchLookupB()]);
}, [currentCursor]);

// ✅ split — pagination fires one GET, mount fires the lookups
useEffect(() => {
  void loadLookupA();
  void loadLookupB();
}, [orgId]);

useEffect(() => {
  void loadList(currentCursor);
}, [currentCursor, refreshKey]);
```

**Never put `refetch` (or any callback the hook recreates) in a dependency array.** A function reference that the hook itself owns will change on every render that recreates it, re-running the effect for no semantic reason:

```ts
// ❌ double-fires on every filter / cursor change because refetch's identity changes
useEffect(() => { void refetch(); }, [refetch]);

// ✅ depend on the actual triggering primitive
useEffect(() => { void load(currentCursor); }, [currentCursor]);
```

Audit lint: `grep -rE "void refetch\(\)" apps/<app>/src/hooks` should not match anything inside a `useEffect` deps array.
