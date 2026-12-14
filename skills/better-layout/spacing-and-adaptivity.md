# Spacing and adaptivity

Recipes for control clearance, disclosure cues, edge behavior, breakpoints, shrinking and growth.

## Borderless controls need more clearance

| Between | Starting point |
| --- | --- |
| Adjacent bordered or filled controls, such as buttons and inputs | `12px` |
| Visible glyphs of borderless controls, such as text and icon buttons | `24px` |
| Unrelated control groups | `24px` or more |

Nothing marks where one borderless target ends and the next begins, so the space is the boundary.

```html
<!-- Good: bordered buttons at 12px -->
<div class="flex gap-3">
  <button class="rounded-lg border px-4 py-2">Cancel</button>
  <button class="rounded-lg bg-blue-600 px-4 py-2 text-white">Save</button>
</div>

<!-- Bad: three borderless icon buttons packed at 4px -->
<div class="flex gap-1">
  <button><TrashIcon /></button>
  <button><ArchiveIcon /></button>
  <button><ShareIcon /></button>
</div>
```

## Hint at hidden content

- **Peeking items.** A row of cards that ends exactly at the container edge looks complete, and nobody scrolls it.
- **Disclosure controls.** A collapsed section gets a chevron or a "Show more" control. Its label wording is `better-writing`'s.

The item width sets the peek. Make it `100%` plus one side's padding, minus the gap and the peek, since `100%` is the container's content box. Scroll padding keeps snapped items on the content edge.

```css
.scroller {
  display: flex;
  gap: 12px;
  overflow-x: auto;
  padding-inline: 24px;
  scroll-padding-inline: 24px;
  scroll-snap-type: x mandatory;
}
.scroller > * {
  flex: 0 0 calc(100% - 12px); /* content box + 24px padding - 12px gap - 24px peek */
  scroll-snap-align: start;
}
```

```html
<!-- Tailwind: the same 24px peek -->
<div class="flex gap-3 overflow-x-auto px-6 scroll-px-6 snap-x snap-mandatory">
  <div class="w-[calc(100%-12px)] shrink-0 snap-start">…</div>
  <div class="w-[calc(100%-12px)] shrink-0 snap-start">…</div>
</div>
```

## Content bleeds, controls float

```css
/* Good: full-bleed media inside a constrained article */
.article {
  display: grid;
  grid-template-columns: 1fr min(55ch, calc(100% - 48px)) 1fr;
}
.article > * { grid-column: 2; }
.article > .full-bleed { grid-column: 1 / -1; }
```

A button pressed against the viewport looks like system chrome and clips against curved corners and gesture zones. In landscape the notch takes one side, so each side pads by its own inset.

```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
```

```css
/* Good: inset action bar, clear of the notch in landscape */
.action-bar {
  padding-left: max(16px, env(safe-area-inset-left));
  padding-right: max(16px, env(safe-area-inset-right));
  padding-bottom: calc(16px + env(safe-area-inset-bottom));
}
.action-bar button { width: 100%; }

/* Bad: button glued to three edges, and 100vw adds the scrollbar width */
.action-bar button {
  width: 100vw;
  position: fixed;
  bottom: 0;
}
```

A floating button sits on one physical side, so an override moves it in RTL:

```css
.fab {
  position: fixed;
  right: calc(16px + env(safe-area-inset-right));
  bottom: calc(16px + env(safe-area-inset-bottom));
}
[dir="rtl"] .fab {
  right: auto;
  left: calc(16px + env(safe-area-inset-left));
}

/* Sticky chrome never covers an anchor target or a focused element */
html {
  scroll-padding-block-start: var(--header-height);
  scroll-padding-block-end: var(--footer-height);
}

/* Or, where the scroller sets no padding, on each anchor target. Never both */
[id] {
  scroll-margin-block-start: var(--header-height);
}
```

## Hold structure until it breaks

A layout stops fitting where the sidebar squeezes content below its minimum measure, or a card grid drops below a usable column width.

```css
/* Good: component adapts to its container */
.card-list { container-type: inline-size; }
@container (width < 400px) {
  .card { grid-template-columns: 1fr; }
}

/* Bad: viewport media query breaks the card inside a narrow sidebar */
@media (max-width: 48em) {
  .card { grid-template-columns: 1fr; }
}
```

A query styles only descendants of the container, never the container itself. `container-type: inline-size` adds size containment, so the container no longer takes its width from its content. A shrink-to-fit container such as a flex item with no width, an inline-block or an absolutely positioned box collapses to zero.

## Say which children shrink

```html
<!-- Good: the avatar keeps its size, and the text column shrinks so each line truncates -->
<div class="flex items-center gap-2">
  <div class="grid size-8 shrink-0 place-items-center rounded-full bg-zinc-200">AK</div>
  <div class="min-w-0">
    <p class="truncate">A very long display name</p>
    <p class="truncate text-sm text-zinc-500">a.very.long.address@example.com</p>
  </div>
</div>

<!-- Bad: the text column won't shrink below its longest line, so the row overflows and the avatar squashes into a capsule -->
<div class="flex items-center gap-2">
  <div class="grid size-8 place-items-center rounded-full bg-zinc-200">AK</div>
  <div>
    <p class="truncate">A very long display name</p>
    <p class="truncate text-sm text-zinc-500">a.very.long.address@example.com</p>
  </div>
</div>
```

```css
/* Good: the same row, a track that can shrink below a long word, and a table that scrolls on its own */
.avatar { width: 32px; height: 32px; border-radius: 50%; flex-shrink: 0; }
.text { min-width: 0; }
.grid { grid-template-columns: minmax(0, 1fr); }
.table-wrap { overflow-x: auto; }

/* Bad: the track grows to its content and overflows the viewport */
.grid { grid-template-columns: 1fr; }
```

## Plan for growth and clipping

```css
/* Good: label defines the size, and the row wraps */
.button { padding-inline: 16px; max-width: 100%; }
.button-row { display: flex; flex-wrap: wrap; gap: 12px; }

/* Bad: German will overflow or truncate */
.button { width: 96px; overflow: hidden; }
```

Where a box must cap its height, pair `max-height` with `overflow-y: auto`.

Typical clip-prone spots are the bottom edge of a resizable pane, the bottom of a modal taller than the viewport and anything the on-screen keyboard covers:

- Size full-height panes with `100dvh` or `100svh`, not `100vh`, which ignores mobile browser toolbars.
- Give a modal `max-height: 100dvh`, a scrolling body and an action row outside the scroll area.
- By default the keyboard shrinks only the visual viewport, so it covers anything `position: fixed` at the bottom. Where the browser supports it, `interactive-widget=resizes-content` in the viewport meta resizes the layout instead.
