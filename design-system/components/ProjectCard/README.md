# ProjectCard

One project in the Projects grid, now a bento layout: the first, most-impressive project takes `project-card featured` — it spans the full row as one column with the same anatomy as every other card, marked out by its eyebrow and the span. Every other project is an even `project-card` tile beneath it. Exactly one featured card per page; more than one and nothing reads as "the" featured project anymore.

The consumer provides: project name, one-line description, the tag list, whichever links actually exist, optionally a generalised meta line (`project-meta`: sector and period, never a client's name) and a note saying why a card has no link (`project-note`), and (for the featured card only) an "eyebrow" like "Featured" or "Latest".

Do:
- Pick the featured project by what it proves, not what's newest — the one with the clearest outcome or the most relevant stack for the role you want.
- Let the tags carry technical detail; the description says what it does and for whom.

Don't:
- Don't feature more than one card, and don't feature a project with no working link.
- Don't use `project-card` for a role at a company — that's `ExperienceItem`.

Anatomy: every card is `.project-body` then `.project-footer`, in that reading order. The body runs eyebrow → title → meta → description → tags, so the tags sit under the sentence they qualify; the footer holds the note and the route it explains, behind a `border` hairline (decorative, so not `border-strong`). Spacing inside the body is margins on a gap-less column — eyebrow → title `space-1`, title → meta `space-1`, prose `space-3`, tags `space-4` — and tags to hairline is the card's `space-6` gap in every card at every width.

Plain cards line up with their row-mates: each spans two rows of `.project-grid` as a subgrid, so siblings share one body track and one footer track. Their hairlines then sit at the same height whatever the copy length, and the bottom-aligned footers put the routes on one baseline. Without it the routes line up but the hairlines don't, because one footer carries a note and the other doesn't. Browsers without subgrid fall back to the flex column with the footer pushed down — routes aligned, hairlines not, nothing broken.

The featured card is one full-width column, not a two-pane split: split as body | footer, the right pane held only the note and route and sat half empty at every wide width. The title stays `h2` (an `h1`-sized card title would match the section title above it and flatten the hierarchy), and the description is held to `measure-prose`, which it would otherwise overrun at the full row. Its footer is a row — note left, route right — and stacks note-over-route at 720px and below.
