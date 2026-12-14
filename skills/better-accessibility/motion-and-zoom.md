# Motion and zoom

`prefers-reduced-motion`, timed UI, zoom and reflow.

## prefers-reduced-motion

Reduced motion targets vestibular triggers, not feedback. The criterion is 2.3.3 at AAA, and motion that ignores the preference is still an escalation trigger in [reporting.md](reporting.md). The CSS, Tailwind and library recipes are `better-motion`'s.

| Gate or stop | Keep |
| --- | --- |
| Parallax scrolling | Loading spinners and progress |
| Autoplaying video, GIFs, looping decoration | Instant state changes, such as a hover color or a focus ring |
| Slides, scales, zooms and spins across the screen | Brief functional feedback, such as a button press |
| Smooth scrolling and auto-rotating carousels | Opacity fades |

## Autoplay and timed UI

- **Looping media counts** (2.2.2). A muted looping hero video needs the pause, stop or hide control too.
- **Explicit dismissal over timers.** Auto-dismissal suits low-stakes confirmations and nothing else.
- **Pause on attention.** Where a toast must time out, give it at least 5 seconds, and pause the timer while it is hovered or focused.
- **Never put critical information only in a timed element.** A vanished toast with the only link to an undo action is data loss on a schedule.

## Zoom and reflow

The 320px of 1.4.10 is a 1280px viewport at 400% zoom. Genuinely 2D content is the exception: tables, maps and code blocks scroll inside their own container.

Breakpoint placement and units belong to `better-layout`.
