# Changelog

Dated records of changes. Each entry names where the current statement lives;
the entry itself is not the current statement.

## Unreleased

- 2026-12-03: Decided that near-exact results are mainly a display matter:
  stored values follow IEEE 754, and individual functions may snap to exact
  results (#91). Recorded on the Numbers and display wiki page, Near-exact
  results section.
- 2026-12-03: Decided which functions snap to exact results and within what
  tolerance (#92). Recorded on the Numbers and display wiki page, Near-exact
  results section.
- 2026-12-03: Decided that complex functions with branch cuts follow Kahan's
  conventions (C99 Annex G), with the sign of a zero part choosing the side of
  the cut. Recorded on the Numbers and display wiki page, Complex numbers
  section.
