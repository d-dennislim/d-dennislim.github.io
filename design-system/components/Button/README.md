# Button

Two variants only. `btn-primary` is `brand`-filled — use it once per view for the single most-wanted action (usually "Email me" in the hero). `btn-secondary` is outline-on-`border` — everything else: GitHub, LinkedIn, résumé download, a project's secondary link when it needs button weight instead of a plain text link.

The consumer provides: the label (a verb or destination, e.g. "Email me", "Download résumé") and the href.

Do:
- Use `btn-secondary` for every non-primary action in the same view; don't mix in a third visual treatment.
- Keep labels to 1–3 words.

Don't:
- Don't use two `btn-primary`s in the same view — if two actions feel equally important, they aren't; pick one.

Unavailable actions: for an action whose destination doesn't exist yet, use a `<button>` with `aria-disabled="true"`, a `title` giving the reason, and the same reason in a `.visually-hidden` span — not the `disabled` attribute, which removes the control from the tab order and often from the accessibility tree. `aria-disabled` keeps pointer events so the `not-allowed` cursor and the tooltip actually appear; hover and active are reset to the variant's resting state so it never lights up as if it were live. Never put `aria-disabled` on an `<a href>`: the link still navigates.
