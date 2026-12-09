# ThemeToggle

The manual light/dark switch, and the `.icon-button` it is built on. The page follows `prefers-color-scheme` by default; the toggle overrides it by setting `data-theme="light"` or `data-theme="dark"` on `<html>` and remembering the choice in `localStorage`.

The consumer provides: the two glyphs (inline SVG, outlined, 1.5px stroke — see Iconography), an accessible name, and the small script that flips `data-theme`, writes `localStorage` and keeps `aria-pressed` and the label in step.

It sits in the navbar's `.navbar-end`, beside the `.navbar-links` list rather than inside it, so it is never announced as a sixth section link.

Do:
- Show the glyph for what pressing it will do: the moon in light mode, the sun in dark. Which glyph shows is decided in CSS off the same resolved-theme pair tokens.css uses (`prefers-color-scheme` unless `[data-theme]` says otherwise), so it is correct at first paint and with JavaScript off.
- Set the stored theme with a small blocking inline script in `<head>`, before first paint, so a reader who chose dark never sees a flash of light.
- Use `.icon-button` for any other glyph-only control, so it inherits the 44px target, the `ink-muted` → `brand` hover and the 24px (`space-6`) glyph without restating them.

Don't:
- Don't decide the glyph in JavaScript: a script-chosen glyph is wrong until the script runs and wrong forever without it.
- Don't drop the accessible name; the button has no visible text.
- Don't shrink it below 44px to fit the bar — the navbar wraps instead (see NavBar).
