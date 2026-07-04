# Next.js App — Components, primitives & navigation

## Three-tier structure

**Tier 1 — `packages/ui/src/`** — cross-app primitives shared by every Next.js app (Button, InputField, Modal, Table, Badge, StatCard, PageHeader, Card, Tag, StatusDot, Avatar, Segmented, Toast, Icon, etc.)
- Pure presentation, no business logic, no API calls
- Accept only styling/variant props; use `forwardRef` when wrapping native elements
- Imported as `@org/ui`
- **No unit tests required**

**Tier 2 — `apps/<app>/src/components/ui/`** — app-local presentational shells (`PageShell`, `StatGrid`, `SectionCard`, skeleton primitives, etc.)
- Compose Tier 1 primitives plus app-specific layout decisions (page padding, grid columns, section header borders)
- Live in the app because they encode app-specific layout, not because they belong in the design system yet
- A shell graduates to `packages/ui` only when a second app needs it — never speculatively
- Pure presentation, no business logic, no API calls, no `'use client'` unless they use a browser API
- **No unit tests required**

**Tier 3 — `apps/<app>/src/components/<feature>/`** — feature components (one folder per domain)
- Marked `'use client'` when they use hooks or browser APIs
- Compose Tier 1 primitives and Tier 2 shells; never inline-duplicate the layout primitives
- Receive data via props from a per-feature hook (see `nextjs-data-fetching.md`) — they do **not** call BFF endpoints directly, do **not** read Zustand directly, and do **not** own derived state
- Use `react-hook-form` + Zod for forms
- May manage purely local UI state (`isSubmitting`, `serverError`, hover/focus toggles)
- **Unit tests required** (see `nextjs-testing.md`)

## Component primitives

When a `packages/ui` primitive exists, **use it instead of the native HTML element**. Reaching for `<button>`, `<input>`, `<table>`, `<tr>`, `<td>`, etc. in app code is a code smell — the primitive carries the design tokens, accessibility defaults, and consistency that custom markup loses.

Typical primitives and what they replace:

| Primitive | Replaces |
|---|---|
| `Button` (variants e.g. `primary`, `secondary`/`accent`, `ghost`, `surface`, `danger`, `outline`, `icon`) | `<button>` |
| `InputField` (variants e.g. `default`, `search`, `currency` × sizes `sm`, `md`) | `<input>` |
| `Checkbox` | `<input type="checkbox">` |
| `SelectField` | `<select>` |
| `Table`, `TableHead`, `TableBody`, `TableRow`, `TableHeader`, `TableCell` | `<table>`, `<thead>`, `<tbody>`, `<tr>`, `<th>`, `<td>` |
| `Modal`, `Toast`, `Badge`, `StatCard`, `Card`, `PageHeader`, `Tag`, `StatusDot`, `Avatar`, `Segmented`, `Icon` | corresponding ad-hoc markup |

Keep the project's verified primitive inventory documented — reference only primitives that actually exist; anything else is app-local (do not import a non-existent primitive).

### When the primitive does not fit

If a use case does not fit the primitive's API, **extend the primitive in `packages/ui`** instead of falling back to native markup in app code. Add a variant, an optional prop, or — for `Table*` — pass `style` to override individual values (the primitives merge consumer `style` after their defaults).

Adding a variant is a 1-PR investment that pays off across every feature. Going native means each feature reinvents the styling and accessibility. Examples of variants born from audit-caught native fallbacks:

- `Button variant="ghost"` — quiet "link-shaped" buttons that fire a callback instead of navigating
- `Button variant="dashed-add"` — "+ Add X" CTAs with dashed border
- `InputField variant="currency"` — currency-suffixed decimal input with parse-on-blur; never a raw `<input inputMode="decimal">` parsed manually

**Heuristic:** if you find yourself writing `<button>` with `style={{ background: 'transparent', border: '1px dashed ...' }}` or `<input inputMode="decimal" onBlur={parse}>` — stop and check whether a variant exists. If it does not, open a UI task to add one before shipping the feature.

Going native is justified only when the shape genuinely cannot be expressed by the primitive — for example an inline `<input>` inside a custom stepper container with bespoke width and transparent borders. These are rare; document the reason in a one-line comment when you do it.

### Card / clickable-row exception

A feature row that is *the entire clickable surface* (e.g. a row card, a picker tile) is allowed to render `<button>` natively when the layout is a multi-region grid that doesn't fit `Button`'s text/icon shape. Document the choice in a one-line comment. The moment a 2nd feature needs the same shape, promote it to a `packages/ui` variant and migrate both.

## Styling

- **Prefer CSS modules over inline `<style>` blocks.** A component-local `*.module.css` file beats `<style>{`...`}</style>` injected at the top of a component. The CSS module composes with global tokens (`var(--ds-bg)`, `var(--ds-primary)`, etc. from `@org/ui`'s `tokens.css`) and survives formatting.
- **For state-based styling, prefer class toggles to conditional inline-style objects.** A boolean `isActive` should switch a `.navLinkActive` class on, not rebuild a 15-property style object on every render.
- **Inline `style={...}` is fine for one-off layout** (positioning a single element, a `gap`, a `maxWidth`) — the rule is about repeated/stateful styling, not about banning the prop.

## Navigation

Use Next.js `<Link>` for any in-app navigation. **Never** use `<button onClick={() => router.push(href)}>` to navigate — it is a button pretending to be a link, and it loses:

- Cmd/Ctrl-click and middle-click "open in new tab"
- Right-click → "Open in new tab"
- Next.js automatic prefetching on hover/viewport
- Implicit `role="link"` and the `<a>` semantics screen readers expect

`<Link>` renders a real `<a>`. Style it like a button via a CSS module class if you need a button-shaped link. Add `aria-current="page"` when the link matches the current route so screen readers announce the active item.

`router.push()` is still the right tool for **post-action navigation** — e.g. redirecting after a successful login submit, where the navigation is the consequence of an async result, not a user clicking on something link-shaped.
