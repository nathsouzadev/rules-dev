# Pixel-match Spec Checklist

This rule defines the **minimum set of upfront decisions** a pixel-match spec must carry before it becomes an issue. If any of the 8 dimensions below is left open in the spec, the implementer ends up investigating during implementation — and the cost shows up as post-PR rework (background fixed across multiple commits, stylelint warning backlogs, copy divergences, hover/transition micro-divergences).

Pixel-match work happens against reference HTML/CSS design files (e.g. `.claude/design/project/<page>.html` + sibling CSS). The rule moves the investigation to spec-writing time: the spec author reads the reference once and locks each decision; the implementer then builds without guessing.

## Principle

**A pixel-match spec is not ready until it covers all 8 dimensions below, because each gap delegates investigation to the implementer and re-introduces rework.**

---

## The 8 mandatory sections

### §1. Tokens

For every **color, shadow, gradient, and border-radius** mentioned in the design, the spec declares one of three decisions:

| Decision | How it appears in the spec |
|---|---|
| (a) Existing token in `packages/ui/src/tokens.css` | `background: var(--ds-surface-low)` — cite the exact name |
| (b) New token to create | `--ds-bg-highlight: #1a1a1a` in `packages/ui/src/tokens.css` (raised surface) — proposed name + file |
| (c) Documented `stylelint-disable next-line` | `/* stylelint-disable-next-line color-no-hex -- design-specific gradient stop, see §1 */` — clear reason |

The source-of-truth token files are the shipped design-system token files (`packages/ui/src/tokens.css` and siblings), cross-checked against the design-reference token file when one exists. Always cite the exact token name.

Decision (c) is the last resort — only acceptable for genuinely one-off values (gradient stops, composite shadows with 4+ different rgba values). Every use of (c) gets an inline comment justifying it.

**Why this is §1:** without this upfront decision, every literal hex becomes a silent stylelint warning, and the warning ratchet climbs unnoticed until the next PR breaks the gate.

### §2. Route background

Explicitly declare **which design token goes on the `body` / page root of the route**. Maintain the project's table of token → hex → when-to-use, in this shape (placeholder values — fill with the project's real tokens):

| Token | Hex | When to use |
|---|---|---|
| `var(--ds-bg)` | the project's neutral background | Neutral routes (default) — lists, settings, detail pages |
| `var(--ds-surface-low)` | the project's low-elevation surface | Cards, tables, sidebar, nav panels |
| `var(--ds-surface-highest)` | the project's raised surface | Inputs, surface buttons, avatars, raised panels |

Without this fixed decision in the spec, the page ships with the wrong background and needs iterative fixing (a real case took 4 commits to settle).

### §3. Wrappers and shells

Explicitly declare which composition of shells the route uses, and — when the route **removes** something other pages use — say it out loud:

- Uses the app-local `PageShell` (Tier 2)? Or a route-specific shell?
- Uses `PageHeader` from `@org/ui`? Or replaces it with a standalone banner?
- Cards: `Card padding="none"`? `Card interactive`? Nested `Card`?
- Modals: `Modal` + `ModalHeader` + `ModalFooter` from `@org/ui`?
- Special layout (centered max-width, single-column)?

Reference only primitives that actually exist in the design system's verified inventory — do not import a non-existent primitive; a new shared shell is its own task.

Valid example:
> "Rule 01: `<SettingsPageShell>` (Tier 2, app-local) wraps a centered 760px column. Does NOT reuse the dashboard `PageShell`. Does NOT render `PageHeader` — it opens directly with `SettingsIntro`."

### §4. Enum mapping design × model

When the design uses **state/enum names that differ from the Prisma/model names**, the spec carries an **explicit design → model table**. Without that table, the implementer stalls when choosing the correct `class`.

Example:

| Design | Model (Prisma enum) | CSS class |
|---|---|---|
| `confirmed` | `scheduled` (future date) | `feature__status--confirmed` |
| `pending` | `scheduled` (no confirmation yet) | `feature__status--pending` |
| `done` | `completed` | `feature__status--completed` |
| (no equivalent) | `cancelled` | new: `feature__status--cancelled` (define) |
| (no equivalent) | `no_show` | new: `feature__status--no-show` (define) |

When there is no divergence, mark `§4 — N/A (model and design use the same names)`.

### §5. Animation durations + `prefers-reduced-motion`

For every `:hover`, `transition`, `animation`, or `@keyframes` in the design, the spec carries:

- **Exact duration** (`200ms` / `300ms` / `600ms cubic-bezier(0.4, 0, 0.2, 1)`)
- **Property** (`box-shadow`, `transform`, `opacity`)
- **Matching `@media (prefers-reduced-motion: reduce)` block**

Example:
> "Card hover: `transform: translateY(-2px) 200ms ease-out` + `box-shadow 300ms ease-out`. Reduced motion: `transform: none; transition: none;`."

Without this, animations > 200ms ship with no motion fallback and violate `accessibility.md`.

### §6. `:focus-visible`

For **every interactive element** (Button, `Card interactive`, NavLink, Link, disabled-with-aria CTA, icon-as-button), specify `:focus-visible`:

- `outline` color (token or documented hex)
- `outline-width`
- `outline-offset`
- If `outline` is replaced by `box-shadow`, state it explicitly

Example:
> "Row CTA (`<Link>`): `:focus-visible { outline: 2px solid var(--ds-accent); outline-offset: 2px; }`."

Ties into `accessibility.md` — a `:hover` without a `:focus-visible` breaks keyboard navigation. If the spec doesn't say where the outline goes, the implementer copies the `:hover` and forgets `:focus-visible` (the recurring pattern).

### §7. Mobile in/out of scope

Explicitly declare whether mobile enters the PR or is deferred to a follow-up. If it enters:

- Breakpoint (`@media (max-width: 768px)`)
- `grid-template-areas` / column-count changes
- Visual order when it differs from desktop
- Adjusted font sizes

If it is out:
> "§7 — Mobile out-of-scope. Follow-up filed for when all desktop routes are merged."

Without this declaration, the reviewer asks "and mobile?" on the PR, and the implementer does a post-merge fix or scope grows silently.

### §8. Hook contract pre-existence

Before planning **any change to the hook** (even an error string), confirm via grep / search:

- Does the `use-<feature>` hook exist? In which file?
- Does it expose `isInitialLoading: boolean`?
- Does the return shape match what the spec assumes?
- Does the sibling spec (`tests/unit/hooks/use-<feature>.spec.ts`) exist? (the "Hook ↔ spec pairing" rule in `nextjs-testing.md`)

Example:
> "§8 — Hook `useCustomers` for the `/customers` list. **Confirmed:** `apps/web/src/hooks/use-customers.ts` exists; exposes `{ customers, isInitialLoading, error, refetch }`. Sibling spec exists. This task does **not** modify the hook — it only consumes `isInitialLoading` in the page gate."

Without this pre-check, the spec assumes a shape and the implementer discovers mid-implementation that the hook doesn't expose the field — iterative fix.

---

## Final spec checklist

Paste this checklist **at the bottom of the spec** before marking it ready to publish as an issue:

```
## Pixel-match spec checklist (rule: pixel-match-spec-checklist.md)

- [ ] §1 Tokens — every color/shadow/border-radius mapped (existing token | new token | documented exception)
- [ ] §2 Background — route's background token declared
- [ ] §3 Wrappers — PageShell / PageHeader / Card / Modal decision explicit
- [ ] §4 Enum mapping — design × model table (or "N/A" if no divergence)
- [ ] §5 Animations — duration + reduced-motion per transition
- [ ] §6 :focus-visible — outline per interactive element
- [ ] §7 Mobile — in/out of scope declared
- [ ] §8 Hook contract — pre-existence confirmed
```

When a section is genuinely N/A for the task at hand, mark it as:

```
- [x] §N — N/A (reason: ...)
```

---

## How to apply

When the spec author creates a new pixel-match spec:

1. **Read the reference HTML+CSS line-by-line** (not just the design's description): the page HTML, its sibling component/CSS files, and the design-reference token file, cross-checked against the shipped design-system tokens.
2. **Fill the 8 sections above BEFORE marking the spec ready.** Each section produces concrete decisions (mapping table, token list, durations list, focus-outline list).
3. **Mark the checklist at the bottom** with `[x]` for each covered section — or `[x] §N — N/A (reason: ...)`.
4. **Only then publish the issue.** The implementer must not pull a spec without the checklist marked — if they do, they return the spec for revision before implementation begins. Make this a pre-condition in the implementer's own self-audit checklist.
