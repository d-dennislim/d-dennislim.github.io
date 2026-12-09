# MetricRow

A row of two to four figures, each a `metric` number over a `label` caption. Lives in the hero's console panel, at the head of a case study, and nowhere else — a page that counts things in three places reads as padding.

The consumer provides: each figure and its label, and optionally a one-line note under a figure saying what it's measured against.

Do:
- Use figures you can defend in an interview, with the basis stated somewhere on the page ("34% — monthly EC2 spend, 2023 baseline vs. 2024"). An unqualified percentage is the single most common thing an interviewer probes.
- Keep labels to one or two words in `label`; the note carries any qualification.
- Prefer a real absolute alongside a percentage where the absolute is unremarkable — "34% ($4.2k/mo)" is more credible than either alone.

Don't:
- Don't put a metric here that isn't attributable to work you did, and don't round a number up to look better; if you can't source it, cut the tile.
- Don't exceed four tiles — the row stops scanning as a set.
- Don't use it for a count of technologies or years; those aren't outcomes.

Layout: tiles are flush-left, not centred — centred text would be the only centred text on an otherwise flush-left page — and the first tile has no inline-start padding, so its figure sits on the same edge as the content above it. Columns are sized to content (`auto`, with a 120px floor written as `2 × space-12 + space-6`) rather than equal `1fr`, so a tile with a longer note takes the width a short tile doesn't need instead of breaking into ragged lines. Figures use tabular numerals; label and note use `text-wrap: balance` so no single word sits alone on a line. The row sits `space-6` under its hairline, and the dividers run its full height.
