---
name: better-layout
description: Sets grouping, alignment, reading order, responsive structure and room for translated text, so a layout holds up when it is resized, translated or mirrored.
---

# Layout

This skill sets grouping, alignment, spacing, reading order and responsive structure. It then stress-tests that structure by resizing it, translating it and mirroring it for RTL.

Hit areas and focus behavior belong to `better-accessibility`. Radius, shadows and directional icon mirroring belong to `better-ui`, and animation to `better-motion`. Line length, text spacing and truncation mechanics belong to `better-typography`. How color marks the primary action belongs to `better-colors`, and the words themselves to `better-writing`.

## Failures, not deviations

Write every fix in the project's styling system. Some values here are exact. A missing `min-width: 0`, `minmax(0, 1fr)`, `flex-shrink: 0`, `viewport-fit=cover`, `dvh` or `svh` is a finding wherever it lets content clip or overflow.

The spacing numbers are starting points. They apply only where the project has no spacing scale or density system; otherwise use its tokens. A finding needs a failure you can show, such as a clip, an overlap, a broken mirror or a misread group. A value that differs from these starting points is not one.

## Group with space, not lines

Space groups first, background shapes second, separator lines last and only where space alone can't carry the structure. The gap between groups is at least 2× the gap within one, so `8px` inside a group means `16px` or more between groups. Recipes are in [grouping-and-alignment.md](grouping-and-alignment.md#group-with-space-not-lines).

## Keep controls distinct from content

Give every interactive element a background shape, a border, an underline or a consistent placement zone such as a toolbar. A control styled like the static text beside it does not read as a control. See [grouping-and-alignment.md](grouping-and-alignment.md#keep-controls-distinct-from-content).

## Align to shared edges

Pick a small set of alignment edges and put everything on them. Use one project spacing step per level of nesting, where `16px` is a useful default. See [grouping-and-alignment.md](grouping-and-alignment.md#align-to-shared-edges).

## Logical properties for anything that mirrors

Write direction-dependent layout as leading and trailing: `margin-inline-start`, `padding-inline-end`, `inset-inline-start`, `text-align: start`. Reserve physical left and right for physical geometry such as safe-area insets. The mapping table and the RTL progression rules are in [grouping-and-alignment.md](grouping-and-alignment.md#logical-properties-for-anything-that-mirrors).

## Order by importance

The most important content sits near the top and the leading edge. Within a row, identifying content leads and metadata and actions trail. Visual order matches DOM order, so never move content out of source sequence with `order`, `row-reverse` or grid placement. See [grouping-and-alignment.md](grouping-and-alignment.md#order-by-importance).

## One primary action per view

A task view, such as a form, a dialog or a detail page, has one action that finishes the task. Make it the only primary action. Once more than 3 secondary actions surround it, put them behind a menu.

A toolbar of frequent peer actions, as in an editor or a data table, is the exception and stays visible. Prefer a short view that links deeper over one long view that shows everything at the top level.

## Hint at hidden content

Every piece of off-screen or collapsed content needs a visible cue. Use the project's established cue, let the next item peek `16–32px` past the scroll edge or show a disclosure control. Recipes are in [spacing-and-adaptivity.md](spacing-and-adaptivity.md#hint-at-hidden-content).

A truncated value the user needs has a way to the full text that works by pointer, keyboard and touch, such as an expand control or a detail view. A tooltip alone fails on touch, and a `title` attribute also fails on keyboard. The access requirement is `better-accessibility`'s.

## Borderless controls need more clearance

Without an established density system, start with `12px` between adjacent bordered or filled controls. Leave `24px` between the visible glyphs of borderless text and icon controls, counting each button's own padding. Compact layouts may use less, as long as hit areas never overlap and the controls stay distinct. See [spacing-and-adaptivity.md](spacing-and-adaptivity.md#borderless-controls-need-more-clearance).

## Content bleeds, controls float

Backgrounds and media extend to the viewport edges. Controls and text stay inside the layout margins and safe areas, so a full-width button starts near `16px` inline on mobile. Edge-to-edge actions work only when they follow established platform chrome, account for safe areas and stay distinguishable from system UI.

`env(safe-area-inset-*)` is non-zero only when the viewport meta includes `viewport-fit=cover`.

On a phone, upright or landscape, fixed and sticky bars together stay under about a third of the viewport height, and side padding under about a third of the width. A map or media viewer with overlaid controls is the exception.

Content scrolls beneath sticky chrome. Pad the scroll container by the chrome's height, with `scroll-padding-block-start` for a sticky header and `scroll-padding-block-end` for a sticky footer or banner. Anchored targets and focused elements then never land under it. Where the scroller sets no padding, give in-page anchor targets `scroll-margin-block-start` instead, never both for one header. See [spacing-and-adaptivity.md](spacing-and-adaptivity.md#content-bleeds-controls-float).

## Hold structure until it breaks

Breakpoints come from the content, not device presets. Keep the expanded layout until it stops fitting, then collapse. Prefer container queries for component-level adaptation, and test the smallest and largest supported sizes first.

Write media queries in `em`, such as `48em`, where the codebase allows. At a larger browser font size an `em` query switches to the narrow layout when the text needs it, and a `px` query does not.

When content stops fitting, restructure it. Hiding it, shrinking its text or clipping the overflow makes it fit by losing it. See [spacing-and-adaptivity.md](spacing-and-adaptivity.md#hold-structure-until-it-breaks).

## Say which children shrink

Flex items shrink by default, but never below their content's minimum width. A row that pairs a fixed-size item with text needs both defaults overridden.

Set `flex-shrink: 0` on icons, avatars, checkboxes and icon buttons, or a tight row squashes a circle into a capsule. It goes on the flex item, which is the wrapper when there is one.

Set `min-width: 0` on the child that holds text and `minmax(0, 1fr)` on a `1fr` grid track. Without them a long word, URL, ID or wide table pushes the layout past the viewport.

`overflow-wrap: break-word` and `overflow: clip` do nothing in a flex child until it has `min-width: 0`, and neither does an ellipsis one level inside it. `overflow: hidden`, which `truncate` sets, already lets the flex child itself shrink.

A table, code block or map that cannot reflow scrolls inside its own `overflow-x: auto` container, with a cue per **Hint at hidden content**. See [spacing-and-adaptivity.md](spacing-and-adaptivity.md#say-which-children-shrink).

## Plan for growth and clipping

Translated strings grow, and short ones grow proportionally more, so a one-word button label is the riskiest thing on the screen. Size text containers with `max-width` and `min-height`, never a fixed width or height, and let rows wrap. Test with pseudo-localization and one long-string locale such as German.

Never park a critical action where resizing, zoom or scrolling clips it. Keep it in the normal flow or in stable chrome. The on-screen keyboard covers a fixed bottom bar by default, so a form's submit action stays in the flow after its last field. See [spacing-and-adaptivity.md](spacing-and-adaptivity.md#plan-for-growth-and-clipping).

## Before you finish

| Detection pattern | Fix |
| --- | --- |
| `grid-template-columns: … 1fr` on a track holding long text or a wide table | `minmax(0, 1fr)` |
| `overflow-wrap: break-word` or `overflow: clip` on a flex child, or `truncate` one level inside it, with no `min-width: 0` on the flex child | `min-width: 0` on the flex child |
| `border-radius: 50%`, `rounded-full` or an `<svg>` on a flex child with no `flex-shrink: 0` | `flex-shrink: 0` on the flex item |
| A wide `<table>` or `<pre>` with no `overflow-x: auto` wrapper | Its own scroll container, with a visible cue |
| `width: 100vw` | `width: 100%`; with classic scrollbars `100vw` includes the scrollbar and scrolls horizontally |
| `height: 100vh` or `h-screen` on a full-height mobile pane | `100dvh` or `100svh`, which account for the mobile browser toolbar |
| A form's submit button in a `position: fixed` bar at `bottom: 0` | The submit in the flow after the last field |
| `height:` with a fixed length on a box holding text | `min-height`, or `max-height` with `overflow-y: auto` |
| `@media (max-width: …)` inside a reusable component | `container-type: inline-size` on the component's parent and an `@container` query |
| `container-type: inline-size` on a flex item, inline-block or absolute element with no width | Give it a definite width; size containment collapses a shrink-to-fit box to zero |
| `env(safe-area-inset-*)` with no `viewport-fit=cover` in the viewport meta | Add it, or the insets resolve to `0` |
| `inset-inline-*` or `*-inline-*` combined with `safe-area-inset-left` or `-right` | Physical `left` or `right` with the matching inset, plus a `[dir="rtl"]` override |
| `margin-left`, `padding-right`, `left:`, `float: left`, `text-align: left`, `ml-*` or `text-left` on mirrored UI, away from safe-area insets | The logical form, such as `margin-inline-start`, `float: inline-start` or `ms-*` |
| `translateX`, `transform-origin` naming `left` or `right`, or `background-position: left` on mirrored UI | A `[dir="rtl"]` override; none of them has a logical form |
| `order:`, `order-*`, `row-reverse` or `flex-row-reverse` | Reorder the DOM so source order matches visual order |
| `truncate` or `line-clamp` whose only way to the full text is a `title` attribute | An expand control or a detail view, per `better-accessibility`'s keyboard requirement |
| `position: sticky` or `fixed` at `top: 0` or `bottom: 0` with no matching `scroll-padding-block-*` on the scroller | `scroll-padding-block-start` or `-end` set to the chrome's height |
| `scroll-margin-block-start` on targets inside a scroller that also sets `scroll-padding-block-start` | Keep one; the two add up |
| Several `position: fixed` or `sticky` bars visible at once at a phone width | Merge them or let one scroll away until they take under a third of the height |
| `padding-inline`, `px-*` or `vw` side padding that is not reduced at a phone width | A smaller step at narrow widths, such as `16px` |
| `@media` in `px`, such as `(max-width: 768px)` | The same breakpoint in `em`, such as `48em` |
| `@media` at a device width, such as `375px`, `390px` or `414px`, where the content does not break | Move it to the width where the content stops fitting |
| `overflow-x: hidden` or `overflow-x-hidden` on `html`, `body` or a page wrapper | Fix each element that overflows; the declaration only hides it |
| `display: none`, `hidden` or `max-md:hidden` on content or a control under a narrow-width query | Restructure it, such as into a menu or a stacked row, so it stays reachable |
| `zoom`, `transform: scale(` or a smaller body `font-size` under a narrow-width query | Let the content wrap or restack at its own size |

## Reporting

**Verification.** Without a browser, check logical properties in place of physical ones, container and media queries against the supported viewport list and DOM order against visual order. Check that every truncation has a way to the full text and that no box holding text has a fixed height. With one, check every supported width, 320px, 200% zoom, the RTL mirror and a pseudo-localized build. Report every check you could not run as `Not verified`.

A standalone review takes its severity ladder and format from [reporting.md](reporting.md).
