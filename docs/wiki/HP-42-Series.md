# HP 42 series

Reference material for issue #16. References only; nothing here is a design
or a decision. Product names are trademarks of their respective owners.

## Manuals

| Document | Edition and date | Part number | Source |
|---|---|---|---|
| HP-42S Owner's Manual (English) | Edition 7, March 1994; 362 pages | 00042-90001 | [HP Calculator Literature, item 929](https://literature.hpcalc.org/items/929) |
| HP-42S Programming Examples & Techniques (English) | Edition 1, July 1988; 240 pages | 00042-90020 | [HP Calculator Literature, item 934](https://literature.hpcalc.org/items/934) |
| HP-42S Quick Reference Guide | October 1988; 20 pages | 92222E | [HP Calculator Literature, item 936](https://literature.hpcalc.org/items/936) |

Owner's manuals in German, French, Spanish, and Portuguese are also listed at
[HP Calculator Literature](https://literature.hpcalc.org/items/932). All are
community scans, not HP releases.

## Device facts

| Item | HP-42S | Source |
|---|---|---|
| Introduced, discontinued | 31 October 1988; 1 March 1996 | [Finseth HP data](https://www.finseth.com/hpdata/hp42s.php) |
| Arithmetic | BCD decimal: 12 digits shown, 15 internal | [Finseth HP data](https://www.finseth.com/hpdata/hp42s.php) |
| Range | ±9.99999999999E499 shown; to E49999 internally | [Finseth HP data](https://www.finseth.com/hpdata/hp42s.php) |
| Display | Dot-matrix LCD, 2 lines × 22 characters | [Finseth HP data](https://www.finseth.com/hpdata/hp42s.php), [Thimet](https://www.thimet.de/CalcCollection/Calculators/HP-42S/Contents.htm) |
| Memory | 8,192 bytes shared by programs and data | [Thimet](https://www.thimet.de/CalcCollection/Calculators/HP-42S/Contents.htm) |
| Features | Solver, integration, matrices, complex numbers, strings, curve fitting; HP-41 program compatible | [Thimet](https://www.thimet.de/CalcCollection/Calculators/HP-42S/Contents.htm) |

The sources disagree on the display's pixel width: 131 × 16
([Finseth](https://www.finseth.com/hpdata/hp42s.php)) or 132 × 16
([Thimet](https://www.thimet.de/CalcCollection/Calculators/HP-42S/Contents.htm)).

## Variants and firmware

HP made one model, so it is the reference release (per the Device emulation
wiki page); where ROM revisions differ, the latest applies. Its ROM version can be read through a built-in debugger
(ON and LOG together, then the decimal point)
([Thimet](https://www.thimet.de/CalcCollection/Calculators/HP-42S/Contents.htm)),
but no source found lists the ROM revisions or how they differ.

Later implementations, not HP products:

| Implementation | Arithmetic | License | Source |
|---|---|---|---|
| Free42 Decimal | IEEE 754-2008 decimal128: 34 digits, exponent −6143 to +6144 | GPL v2 | [Free42](https://thomasokken.com/free42/) |
| Free42 Binary | IEEE 754 binary64: about 16 digits, exponent ±308 | GPL v2 | [Free42](https://thomasokken.com/free42/) |
| SwissMicros DM42n hardware | Runs Free42 Decimal | Commercial device, open-source Free42 | [SwissMicros](https://www.swissmicros.com/en/products/dm42n) |

Free42 is a clean-room rewrite that uses no HP code or ROM image
([Free42](https://thomasokken.com/free42/)). Free42 Binary is a precedent for
an HP-42S-style calculator running on binary64.

## Gaps

- No list of HP-42S ROM revisions and their differences.
- No source found for the exact key count.

[Home](Home.md)
