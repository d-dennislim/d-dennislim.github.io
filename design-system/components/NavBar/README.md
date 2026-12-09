# NavBar

The page's sticky top bar: a terminal-prompt mark on the left (`jamie@portfolio:~$` — swap the username, keep the `$`, it's the whole joke), section links on the right, a 2px `brand` line underneath instead of a flat hairline so the bar reads as an active strip, not just a divider.

The consumer provides: the prompt text (your own handle) and a list of section links matching the page's actual sections.

Do:
- Mark the current section with `aria-current="page"` so the active-state underline (`brand`) shows without JS.
- Keep the prompt short — a real shell prompt is terse; `name@portfolio:~$` or `name@aws:~$`, not a full sentence.

Don't:
- Don't add a logo image here unless the portfolio has a real personal mark — the prompt mark is the identity, deliberately typographic.
- Don't exceed 5 links; a one-page portfolio has 3–4 sections at most.

Controls that aren't section links — the theme toggle (see ThemeToggle) — go in `.navbar-end`, beside the `<ul class="navbar-links">`, never inside it.

Wrapping: `.navbar`, `.navbar-end` and `.navbar-links` all wrap, and the two inner ones carry `min-width: 0`. Five links plus a toggle can't fit one row at 360px; without wrapping the bar forced a 563px-wide document, a WCAG 1.4.10 reflow failure. `min-width: 0` is the part that matters — a flex item won't shrink below its min-content width by default, so the list overflows instead of wrapping. Below 720px the bar's padding and the link gap step down with `.section`'s.

Anchor offset: in-page jumps land `--anchor-offset` (44px + `space-3`, 56px) below the viewport top via `scroll-padding-top` on `html`, so the sticky bar doesn't cover the section it jumped to. That is one `space-3` short of the 70px bar on purpose: clearing it exactly read as a gap. It is safe only because every anchor target (a `.section`) starts with empty padding — don't point an anchor at content with nothing above it. Jumps glide (`scroll-behavior: smooth`) — only ever in answer to a click — and the global reduced-motion block turns that off by matching `*`; keep that selector on `*`.

Below 720px the bar is `position: static` and the offset is 0. A wrapping bar is 70px, then 106, 174 and 234px at 360px, at widths set by the labels' pixel width rather than the token scale, so no single offset tracks it — and a 234px sticky bar would hold a third of a phone screen.
