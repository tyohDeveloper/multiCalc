# Changelog

Dated records of changes. Each entry names where the current statement lives;
the entry itself is not the current statement.

## Unreleased

## 0.1.0.0 — 2026-12-03

- 2026-12-03 15:55 CST: First tagged checkpoint, documentation only (no code).
  Covers the requirements, wiki, schemas and the decisions below. The leading
  0 means multiCalc is not ready for use. Versions are four-part
  (MAJOR.MAJORFIX.MINORFIX.SPELLING), not SemVer.
- 2026-12-03: Decided that at most one sticky and one one-shot shift combine
  (#47). Recorded on the Keys and keypad wiki page, Shift decisions section.
- 2026-12-03: Decided that a key with no function in a shift state is blank
  and disabled (#49). Recorded on the Keys and keypad wiki page, Shift
  decisions section.
- 2026-12-03: Decided how the shift state is shown: labels, a display
  indicator and a tint (#50). Recorded on the Keys and keypad wiki page,
  Shift decisions section.
- 2026-12-03: Decided how sticky shifts turn on and off (#51). Recorded on
  the Keys and keypad wiki page, Shift decisions section.
- 2026-12-03: Decided the bottom and numeric key functions (#48). Recorded
  on the Keys and keypad wiki page, Shift decisions section.
- 2026-12-03: Decided that values are typed real or complex (#59). Recorded
  on the Numbers and display wiki page, Complex numbers section.
- 2026-12-03: Agreed requirements R1 to R12 (#5). Recorded on the
  Requirements page.
- 2026-12-03: Decided against base-ten floating point (#29). Recorded on the
  Numbers and display wiki page, Base-ten arithmetic section.
- 2026-12-03: Decided on IEEE 754 binary64 above any device's precision
  (#8). Recorded on the Numbers and display wiki page, Standards section.
- 2026-12-03: Decided that arithmetic precision is not a per-calculator
  property (#30). Recorded on the Numbers and display wiki page, Standards
  section.
- 2026-12-03: Decided integer sign, overflow and word sizes (#32). Recorded
  on the Numbers and display wiki page, Integers section.
- 2026-12-03: Decided the four datatypes and their order (#33). Recorded on
  the Numbers and display wiki page, Datatypes section.
- 2026-12-03: Decided a four-level stack for HP-style RPN calculators (#39).
  Recorded on the Functions and execution wiki page, Stack section.
- 2026-12-03: Decided that emulated calculators are device-inspired, not
  faithful emulations (#6). Recorded on the Device emulation wiki page,
  Fidelity section.
- 2026-12-03: Collected reference documentation for the HP 42 series (#16);
  the most current release is the reference. Recorded on the HP 42 series
  wiki page, and the Device emulation wiki page, Reference release section.
- 2026-12-03: Collected reference documentation for the HP 12 series (#17).
  Recorded on the HP 12 series wiki page.
- 2026-12-03: Decided the display modes each calculator offers (#31).
  Recorded on the Numbers and display wiki page, Display section.
- 2026-12-03: Decided that near-exact results are mainly a display matter:
  stored values follow IEEE 754, and individual functions may snap to exact
  results (#91). Recorded on the Numbers and display wiki page, Near-exact
  results section.
- 2026-12-03 15:03 CST: Opened #92, which functions snap to exact results
  and within what tolerance, at high priority. Recorded in issue #92.
- 2026-12-03 15:06 CST: Decided how NaN, infinities and signed zero are
  displayed (#34). Recorded on the Numbers and display wiki page, Special
  values section.
- 2026-12-03 15:08 CST: Amended #34 so non-finite values are never pushed
  onto the stack or stored in memory. Recorded on the Numbers and display
  wiki page, Special values section.
- 2026-12-03 15:09 CST: Decided that IEEE 754 exception flags and rounding
  modes are not needed (#35). Recorded on the Numbers and display wiki page,
  IEEE 754 in JavaScript section.
- 2026-12-03 15:15 CST: Decided that a failed operation restores the stack
  and LAST X (#41). Recorded on the Functions and execution wiki page,
  Errors section.
- 2026-12-03 15:15 CST: Decided that the next key press after an error only
  dismisses it (#41). Recorded on the Functions and execution wiki page,
  Errors section.
- 2026-12-03 15:15 CST: Decided that errors use more than one signal, never
  color alone (#41). Recorded on the Functions and execution wiki page,
  Errors section.
- 2026-12-03 15:16 CST: Decided the fixed list of error kinds (#41).
  Recorded on the Functions and execution wiki page, Errors section.
- 2026-12-03 15:16 CST: Decided that error wording comes from the locale
  file, with an optional device-style override (#41). Recorded on the
  Functions and execution wiki page, Errors section.
- 2026-12-03 15:16 CST: Decided that error messages name the function (#41).
  Recorded on the Functions and execution wiki page, Errors section.
- 2026-12-03 15:16 CST: Decided that HP-style calculators have no stack
  underflow (#41). Recorded on the Functions and execution wiki page, Errors
  section.
- 2026-12-03 15:24 CST: Decided how IEEE outcomes map to error kinds (#41).
  Recorded on the Functions and execution wiki page, Errors section.
- 2026-12-03 15:24 CST: Decided that error messages show the IEEE value
  where there is one (#41). Recorded on the Functions and execution wiki
  page, Errors section.
- 2026-12-03 15:24 CST: Decided that a non-finite intermediate makes an
  infix expression's result non-finite (#41). Recorded on the Functions and
  execution wiki page, Errors section.
- 2026-12-03 15:25 CST: Decided how incomplete infix expressions are
  handled: trailing parentheses close automatically, and a missing operand
  is the incomplete-expression error (#41). Recorded on the Functions and
  execution wiki page, Errors section.
- 2026-12-03 15:27 CST: Decided how the angle setting works, with
  degree-first reduction (#78). Recorded on the Numbers and display wiki
  page, Angles section.
- 2026-12-03 15:37 CST: Decided which functions snap to exact results and
  within what tolerance (#92). Recorded on the Numbers and display wiki
  page, Near-exact results section.
- 2026-12-03 15:39 CST: Decided that complex functions with branch cuts
  follow Kahan's conventions (C99 Annex G), with the sign of a zero part
  choosing the side of the cut. Recorded on the Numbers and display wiki
  page, Complex numbers section.
