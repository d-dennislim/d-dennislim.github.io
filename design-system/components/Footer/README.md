# Footer

The page's last row: a name/year line (now with an optional one-line joke underneath, mirroring the Certifications section) on the left, and the same contact links from the Hero on the right.

The consumer provides: the name/year line, the joke line (optional — cut it if the Certifications section is cut), and the link list, identical in content to the Hero's.

Don't add anything not already introduced earlier on the page; the footer repeats for convenience, it doesn't add new material — including new jokes; reuse the certifications one rather than writing a second bit.

The footer's content sits in the same centred `container` column as the sections above: its inline padding is `max(space-8, (100% - container) / 2)`, and `space-4` at 720px and below, matching `.section`'s gutter. It needs no `.section-inner` wrapper; without the rule its content ran to the viewport edges on a wide screen while everything above it stopped at the column.
