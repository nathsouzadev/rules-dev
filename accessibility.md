# Accessibility

Accessibility is contract, not polish. Violations always fall into the same recurring patterns; each is listed below with its matching WCAG rule and how the lint (`eslint-plugin-jsx-a11y`) detects it.

## Principle

**Every element that looks interactive must be interactive for real — for mouse, keyboard, and screen reader.** A hover effect with no keyboard handler, a `<div onClick>` with no `role="button"`, a link with `href="#"` that does not navigate — all of these are false positives of interactivity and break keyboard navigation / assistive reading.

When a keyboard/focus/ARIA rule conflicts with the visual design, adjust the design — do not skip the rule.

---

## Interactive controls

### Keyboard handler required when an element has `onClick`

WCAG 2.1.1 (Keyboard). Lint: `jsx-a11y/click-events-have-key-events`, `jsx-a11y/no-static-element-interactions`.

```tsx
// ❌ — works with mouse only
<div onClick={handleSelect}>{label}</div>

// ✅ — keyboard + role + tabIndex
<div
  role="button"
  tabIndex={0}
  onClick={handleSelect}
  onKeyDown={(e) => { if (e.key === 'Enter' || e.key === ' ') handleSelect(); }}
>
  {label}
</div>

// ✅✅ — better still: use the right primitive (Button from @org/ui), not <div>
<Button onClick={handleSelect}>{label}</Button>
```

Carve-out: the rule in `nextjs-components.md` still applies — a primitive from `@org/ui` (`Button`, `Card interactive`, etc.) must be preferred over `<div role="button">`. This rule covers the cases where the primitive itself needs, internally, the keyboard handling.

### Card / wrapper as interactive surface — needs `tabIndex`, `role`, and keyboard handler

WCAG 2.1.1 + 4.1.2. Lint: `jsx-a11y/interactive-supports-focus`.

When a `Card`, `<li>`, `<section>`, or any wrapper receives `onClick` or simulates a click (hover-elevation, cursor-pointer), it needs:

- `tabIndex={0}` — enters the Tab flow
- `role="button"` or `role="link"` — the screen reader announces the type
- `onKeyDown` reacting to `Enter` and ` ` (Space)
- `aria-label` when the visible content is not enough to describe the action

The `Card` component from `@org/ui` with `interactive=true` should apply these attributes automatically. If it is missing, **open an issue against the design system instead of duplicating the handling in every usage**.

### Never nest focusable controls

WCAG 4.1.2. Lint: partial — `jsx-a11y` does not catch every case.

```tsx
// ❌ — button inside card-as-button: the screen reader announces two overlapping targets
<Card interactive onClick={openDrawer}>
  <Button onClick={(e) => { e.stopPropagation(); markFavorite(); }}>★</Button>
</Card>

// ✅ — separate the clickable areas without nesting
<Card>
  <button onClick={openDrawer}>{title}</button>
  <Button onClick={markFavorite}>★</Button>
</Card>
```

If the design requires a whole clickable card **and** an internal action button, the correct pattern is for the card **not** to be a control (it renders as `<article>` or `<li>`), and the primary action becomes a link/button visually the size of the card but semantically unique.

---

## Visible focus

### `:focus-visible` required when a hover effect exists

WCAG 2.4.7 (Focus Visible). No lint — depends on CSS review.

If the component has `:hover { background: ...; transform: ...; }`, it must have `:focus-visible { outline: ...; }`. Hover without focus-visible means keyboard users cannot see where they are. Use the project's design tokens for the focus accent color.

```css
/* ❌ */
.button:hover {
  background: var(--ds-primary-hover);
}

/* ✅ */
.button:hover,
.button:focus-visible {
  background: var(--ds-primary-hover);
}

.button:focus-visible {
  outline: 2px solid var(--ds-accent);
  outline-offset: 2px;
}
```

The browser's default outline **does not count** — Next.js + a modern reset frequently suppress it. Always write an explicit `:focus-visible` with `outline` or `box-shadow` that highlights the element.

### Do not replace `outline` with `none` without a substitute

If `outline: none` is necessary (e.g., the whole area already gets a highlight `box-shadow`), confirm the focus stays visible **by another means**. Comment in the CSS: `/* focus indicated by box-shadow on container */`.

---

## ARIA and state

### `aria-expanded` on every disclosure (accordion, drawer, menu)

WCAG 4.1.2. Lint: `jsx-a11y/role-has-required-aria-props` partial.

```tsx
// ❌
<button onClick={() => setOpen(!open)}>Filters</button>

// ✅
<button
  onClick={() => setOpen(!open)}
  aria-expanded={open}
  aria-controls="filters-panel"
>
  Filters
</button>
<div id="filters-panel" hidden={!open}>…</div>
```

### `aria-current="page"` on nav links matching the current route

WCAG 4.1.2. Lint: not captured. Catch it in code review.

```tsx
<Link href="/customers" aria-current={pathname === '/customers' ? 'page' : undefined}>
  Customers
</Link>
```

### `readOnly` vs `disabled` — never both at once

Lint: not captured. `disabled` removes the input from the Tab flow and from the screen reader. `readOnly` keeps the content readable and copyable but prevents editing. **`disabled readOnly` is redundant and ambiguous** — pick one.

---

## Motion

### Respect `prefers-reduced-motion`

WCAG 2.3.3 (extended). No lint.

Any animation with a duration > 200ms (drawer transition, card expansion, smooth scroll) needs to be wrapped in `@media (prefers-reduced-motion: reduce)` that disables or shortens the animation.

```css
.drawer {
  transition: transform 320ms ease-out;
}

@media (prefers-reduced-motion: reduce) {
  .drawer {
    transition: none;
  }
}
```

Apply it to the class — do not try to do this in inline `style={{ transition: ... }}`. Inline style ignores the media query.

---

## Images, icons, non-text elements

### `alt` on `<img>` is mandatory

Lint: `jsx-a11y/alt-text`.

- Decorative image: `alt=""` (explicit empty string; removes it from the screen reader flow)
- Informative image: `alt="<short, useful description>"`
- Never: omit the attribute

### Icon-as-button needs `aria-label`

```tsx
// ❌
<Button variant="icon" onClick={close}><X /></Button>

// ✅ — label in the product language (see i18n.md)
<Button variant="icon" onClick={close} aria-label="Fechar diálogo"><X /></Button>
```

---

## Semantic structure

### Use the right HTML element before reaching for `role`

`<button>` > `<div role="button">`. `<a href>` > `<button onClick={() => router.push}>`. The right element already carries its role, keyboard handler, and state. ARIA roles are for filling gaps — not for rebuilding what HTML already gives you.

### Heading hierarchy does not skip levels

WCAG 1.3.1. No robust lint. `h1` → `h2` → `h3` in order; never jump from `h1` straight to `h3`. When the design calls for a specific font size, adjust it with CSS — do not change the heading's semantic level.

---

## Code review checklist — accessibility

Add to the self-audit for any PR touching app components or `packages/ui/src/**`:

- [ ] Every `onClick` on a non-button/link element has `onKeyDown` + `tabIndex={0}` + `role="button"|"link"`
- [ ] Every `:hover` rule with a visual change has a matching `:focus-visible`
- [ ] Every animation > 200ms has a fallback in `@media (prefers-reduced-motion: reduce)`
- [ ] Every disclosure (drawer, accordion, menu) has `aria-expanded` + `aria-controls`
- [ ] Every informative image has `alt`; decorative has `alt=""`
- [ ] Every icon-as-button has `aria-label`
- [ ] No interactive control is nested inside another interactive control
- [ ] Lint passes with no new `jsx-a11y/*` warnings

---

## Lint

`eslint-plugin-jsx-a11y` must be plugged into the shared ESLint config (`@org/config/eslint-next`) with the key rules at `warn` level. The goal is to escalate everything to `error` once the backlog of existing violations reaches zero. Every PR should reduce that counter — never increase it.

To measure the backlog: `npm run lint -w <web-app> 2>&1 | grep -c "jsx-a11y/"`.
