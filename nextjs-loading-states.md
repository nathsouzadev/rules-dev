# Next.js App — Loading states

## `loading.tsx` convention

**Every dashboard page must ship with a sibling `loading.tsx`.** Use the Next.js `loading.tsx` file convention to render a route-level skeleton during navigation and Suspense waits. Place `loading.tsx` next to the matching `page.tsx`. Adding a new page without its `loading.tsx` is a missing-file bug — treat it as you would treat shipping a component without its required test.

Rules:
- **Every `app/(dashboard)/<route>/page.tsx` MUST have an adjacent `loading.tsx`.** The only carve-out is a page that renders zero hooks and zero async work — i.e. pure static constants only. The moment the page imports `useCurrentUser`, a `use-<feature>` hook, or any other client-side fetcher, the `loading.tsx` is mandatory. Code review and PR templates should call this out explicitly.
- The skeleton **renders the same shell composition as the real page** — `PageShell` + `PageHeaderSkeleton` + `StatGridSkeleton` + `SectionCardSkeleton` (with N row skeletons matching the average list height). The user should perceive the layout as "settling," not "popping in."
- Never use a plain spinner or "Loading…" text at the route level. Spinners are reserved for inline async actions (button submit, modal confirm).
- Skeletons are Tier 2 components — pure presentation, **no unit tests required**.
- Do not duplicate skeleton CSS. Build composite skeletons (`SectionCardSkeleton`, `StatGridSkeleton`) on top of the base `Skeleton` primitive in `apps/<app>/src/components/ui/skeleton.tsx`.
- Match the skeleton's `StatGridSkeleton cards={N}` and `SectionCardSkeleton rows={N}` props to the real page's stat-card count and average list length. The skeleton lying about the layout is worse than no skeleton.

## `loading.tsx` is not enough — gate the page on `isInitialLoading`

Next.js shows `loading.tsx` only during server-side navigation/Suspense waits. Once the client-rendered page mounts, the route-level skeleton vanishes — even though `useCurrentUser` and the per-feature data hook are still in flight. Without an in-page guard, the user sees an empty layout for ~100–800ms while data loads, with stat cards and tables flashing zeroed values before snapping to the real numbers.

**Rule:** every per-feature data hook MUST expose an `isInitialLoading: boolean` flag. The flag is `true` from mount until the first fetch resolves (or until the scoping identity — e.g. `orgId` — becomes available and the first fetch completes). It does NOT flip back to `true` for subsequent refetches — those are signaled by `isLoading`, which the page can show inline (e.g. on the table) without unmounting.

The page guards rendering on **both** flags and renders the same skeleton composition as `loading.tsx` while either is true:

```tsx
'use client';

import { useCurrentUser } from '@/hooks/use-current-user';
import { useServices } from '@/hooks/use-services';
import { PageShell } from '@/components/ui/page-shell';
import { PageHeaderSkeleton } from '@/components/ui/page-header-skeleton';
import { StatGridSkeleton } from '@/components/ui/stat-grid-skeleton';
import { SectionCardSkeleton } from '@/components/ui/section-card-skeleton';

export default function ServicesPage() {
  const { user, isLoading: userLoading } = useCurrentUser();
  const { services, isInitialLoading } = useServices({ orgId: user?.orgId });

  if (userLoading || isInitialLoading) {
    return (
      <PageShell>
        <PageHeaderSkeleton />
        <StatGridSkeleton />
        <SectionCardSkeleton rows={8} />
      </PageShell>
    );
  }

  return <PageShell>{/* real content */}</PageShell>;
}
```

**Forbidden:**
- `if (userLoading) return <div>Loading…</div>` — text spinners are banned at the route level, and they leave data-loading invisible.
- Gating only on `userLoading` — the page renders empty stats during the data hook's first fetch.
- Flipping `isInitialLoading` back to `true` on user-driven refetches (filters, search, pagination). Those are `isLoading`, scoped to the table/list inline.

**Hook implementation pattern:** track a `hasLoadedOnce` boolean in `useState`, flip it to `true` in `.finally()` of the first successful fetch, and derive `isInitialLoading: !orgId || !hasLoadedOnce` in the return value.
