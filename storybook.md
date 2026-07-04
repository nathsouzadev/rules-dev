# Storybook

Stories exist to document **what the real component renders in each state** — not to present a similar-looking visual re-implementation. When the story diverges from reality, it becomes lying documentation: it gives the impression of visual coverage without covering anything.

## Principle

**The story imports the real component and renders it.** If the real component has hooks that fetch, mock the hooks (not the page). If the component composes shells, import the whole page (not a duplicated composition in the story).

A story that renders a parallel shell is a worse code smell than markup duplication — because it gives the *appearance* of verifying the component while verifying something else.

---

## Page stories import the real page

For every `apps/<app>/src/app/<route>/page.stories.tsx`:

```tsx
// ❌ — re-declares a local shell that can drift from the real page
import type { Meta, StoryObj } from '@storybook/react';
import { PageShell } from '@/components/ui/page-shell';

function AppointmentsPageShell() {
  return <PageShell>{/* hand-rolled composition */}</PageShell>;
}

const meta: Meta<typeof AppointmentsPageShell> = {
  component: AppointmentsPageShell,
};
export default meta;
```

```tsx
// ✅ — imports and renders the real page; mocks the hooks it uses
import type { Meta, StoryObj } from '@storybook/react';
import AppointmentsPage from './page';
import { withMockedHook } from '@/test-utils/storybook/with-mocked-hook';
import { appointmentsFixtures } from '@/fixtures/appointments';

const meta: Meta<typeof AppointmentsPage> = {
  component: AppointmentsPage,
};
export default meta;

type Story = StoryObj<typeof AppointmentsPage>;

export const Default: Story = {
  decorators: [
    withMockedHook('use-appointments', { appointments: appointmentsFixtures, isInitialLoading: false }),
  ],
};
```

**The mechanical criterion:** every `page.stories.tsx` file must contain `from './page'`. If that line is missing, the story is re-implementing — not documenting.

Carve-out: stories for **primitives** (`packages/ui/src/button.stories.tsx`) render the primitive, not a page — there `meta.component` points to the primitive and there is no "real page" to import. The rule applies to `apps/<app>/src/app/<route>/page.stories.tsx`.

---

## Mandatory exports per page story

Every `page.stories.tsx` exports at least four stories:

```tsx
export const Default: Story = { /* full data */ };
export const Loading: Story = { /* isInitialLoading: true */ };
export const Empty: Story = { /* empty data */ };
export const Error: Story = { /* hook error: { error: Error, ... } */ };
```

`Default` is mandatory — without it, Storybook has no entrypoint for the standard render. The other three may be combined when applicable (e.g. `LoadingEmpty` for a mixed state), but the three scenarios must be covered.

For pages with specific sub-states (tab switching, modal open, drawer expanded), add stories with descriptive names: `DefaultWithDetailsTab`, `EmptyForOwner`, etc.

---

## `args` always explicit

```tsx
// ❌ — implicit args: the reader has to open the page file to understand
export const Default: Story = {};

// ✅ — explicit args even when they match the page default
export const Default: Story = {
  args: {
    // none — page reads everything from hooks
  },
};

export const WithPreselectedTab: Story = {
  args: { initialTab: 'notes' },
};
```

When the page receives no args (all data comes from hooks), say so explicitly in a comment — so the reader doesn't need to open the page to confirm.

---

## No inline `style={{...}}`

Stories inherit the same principle as `nextjs-components.md`: CSS via tokens + classes, not inline. If the story needs margin, padding, or maxWidth for display, use a `decorators` array with a wrapper that applies it via a class.

```tsx
// ❌
export const Default: Story = {
  render: () => (
    <div style={{ maxWidth: 1200, margin: '0 auto', padding: 24 }}>
      <AppointmentsPage />
    </div>
  ),
};

// ✅
export const Default: Story = {
  decorators: [
    (Story) => <div className="storybook-page-frame"><Story /></div>,
  ],
};
```

The `nextjs-components.md` carve-out (inline style acceptable for one-off layout) still holds — but in stories, decorators are almost always more reusable.

---

## Strings in the product language — same rule as the app

Every visible string in a story is in the product language, same as the real app (see `i18n.md`). Empty states, mock labels, fixtures — everything. A story in the wrong language induces copy-paste into real code and the violation leaks into the product.

---

## Reusable mock helpers

When the page depends on a hook, use `withMockedHook` instead of rewriting the mock in each story:

```tsx
import { withMockedHook } from '@/test-utils/storybook/with-mocked-hook';

export const Loading: Story = {
  decorators: [
    withMockedHook('use-appointments', { appointments: [], isInitialLoading: true }),
  ],
};
```

If `withMockedHook` doesn't yet support the hook you need, **extend the helper** instead of creating an ad-hoc mock in the story. A hook mocked in different ways across N stories becomes N drift points.

---

## Fixtures

Every story that needs data consumes fixtures from `apps/<app>/src/fixtures/<feature>.ts` — it does not declare data inline.

Fixtures follow the ID rule from `unit-tests.md`: **`randomUUID()` from `crypto`, never a hardcoded string**. Even for Storybook. The "ids via `randomUUID`" rule applies to `tests/`, `fixtures/`, `stories/`, and anywhere else the id represents a production UUID.

```tsx
// ❌
export const sessionFixtures = [{ id: 'session-1', /* ... */ }];

// ✅
import { randomUUID } from 'crypto';
export const sessionFixtures = [{ id: randomUUID(), /* ... */ }];
```

---

## Code review checklist — Storybook

When the diff touches `apps/<app>/src/app/<route>/page.stories.tsx`:

- [ ] `import <PageName> from './page'` exists at the top
- [ ] `meta.component` points to the real page, not a local shell
- [ ] `Default`, `Loading`, `Empty`, `Error` exported (or explicit justification for what's missing)
- [ ] Explicit `args` on each export (even when empty)
- [ ] No inline `style={{...}}` (decorators with a class when layout is needed)
- [ ] Strings in the product language
- [ ] Fixtures imported from `apps/<app>/src/fixtures/`, not inline
- [ ] Fixture ids via `randomUUID()`

---

## Follow-up automation

A custom ESLint rule can verify via AST that `apps/<app>/src/app/**/page.stories.tsx` contains an import from `'./page'` and that `meta.component` references that import. Until it exists, the review checklist is the gate.
