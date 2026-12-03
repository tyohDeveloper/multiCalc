# HP 12 series

Reference material for issue #17. References only; nothing here is a design
or a decision. Product names are trademarks of their respective owners.

## Manuals

| Document | Edition and date | Part number | Source |
|---|---|---|---|
| HP 12C User's Guide (English) | Edition 5, April 2008; 213 pages | — | [HP Calculator Literature](https://literature.hpcalc.org/official/hp12c-ug-en.pdf) (HP release) |
| HP 12c User's Guide (English) | Edition 4 | — | [HP](https://h10032.www1.hp.com/ctg/Manual/c00363319.pdf) |
| HP-12C Owner's Handbook and Problem-Solving Guide | Edition 2, January 1992 | 00012-90001 | [HP Calculator Literature](https://literature.hpcalc.org/community/hp12c-oh-en.pdf) |
| HP-12C Solutions Handbook | Revision F, July 1987; 156 pages | 00012-90009 | [HP Calculator Literature, item 569](https://literature.hpcalc.org/items/569) |
| HP 12C Quick Start Guide | Edition 1 | F2230-90201 | [HP](http://h10032.www1.hp.com/ctg/Manual/c01798099.pdf) |
| HP 12c Platinum User's Guide (English) | Edition 5, August 2007; 288 pages | F2231AA-90001 | [HP Calculator Literature, item 71](https://literature.hpcalc.org/items/71) (HP release) |
| HP 12C Platinum Owner's Handbook and Problem-Solving Guide | 2003; 213 pages | — | [HP](http://h10032.www1.hp.com/ctg/Manual/bpia5309.pdf) |
| HP 12C Platinum Solutions Handbook | — | — | [HP](https://h10032.www1.hp.com/ctg/Manual/c00367123.pdf) |

## Device facts

| Item | HP-12C | Source |
|---|---|---|
| Introduced | 1 September 1981 (still sold) | [Finseth HP data](https://www.finseth.com/hpdata/hp12c.php) |
| Arithmetic | Decimal, 10 significant digits | [Finseth HP data](https://www.finseth.com/hpdata/hp12c.php) |
| Range | 1E−99 to 9.999999999E99 | [Finseth HP data](https://www.finseth.com/hpdata/hp12c.php) |
| Display | 7-segment LCD, 1 line × 10 digits; or 7 mantissa digits with a 2-digit exponent | [Finseth HP data](https://www.finseth.com/hpdata/hp12c.php) |
| Stack and registers | X, Y, Z, T, LAST X; financial registers n, i, PV, PMT, FV; 20 storage registers, shared with program memory | [Finseth HP data](https://www.finseth.com/hpdata/hp12c.php) |
| Program steps | 99 | [Finseth HP data](https://www.finseth.com/hpdata/hp12c.php) |
| Logic | RPN | [Finseth HP data](https://www.finseth.com/hpdata/hp12c.php) |

The sources disagree on the original processor: Finseth's page names a Saturn
CPU, while the Voyager hardware table lists a Nut-family CPU (1LF5), with
1LE2 as the ROM and RAM chip
([Brouhaha](http://www.brouhaha.com/~eric/hpcalc/voyager/variants.html)). The
Brouhaha table is the more detailed source.

## Variants and firmware

Reference release (most current, per the Device emulation wiki page): the
HP-12C "Euro" (2022, firmware 2015-01-30) for the HP-12C family. For the
Platinum family, the most current release identified is the "2×CR2032" model
(2008, firmware Ver 02).

Two families, with many variants:

| Variant | Year | What changed | Source |
|---|---|---|---|
| HP 12c Platinum "2×CR2032" | 2008 | Second coin cell; same Ver 02 firmware as the "parens" model | [Tangentsoft](https://tangentsoft.com/rpn/wiki?name=Recognizing+HP-12C+Variants) |
| HP-12C original | 1981 | Voyager-series launch model; Nut CPU | [Tangentsoft](https://tangentsoft.com/rpn/wiki?name=Recognizing+HP-12C+Variants) |
| HP-12C 3 V Nut | 2001 | Nut redesign for a lower voltage; one CR2032 cell | [Tangentsoft](https://tangentsoft.com/rpn/wiki?name=Recognizing+HP-12C+Variants) |
| HP 12c Platinum | 2003 | New 6502-compatible hardware; adds algebraic (ALG) mode | [Tangentsoft](https://tangentsoft.com/rpn/wiki?name=Recognizing+HP-12C+Variants), [Brouhaha](http://www.brouhaha.com/~eric/hpcalc/voyager/variants.html) |
| HP 12c Platinum "parens" | 2005 | Adds parentheses for ALG mode, undo, and backspace; firmware Ver 02 | [Tangentsoft](https://tangentsoft.com/rpn/wiki?name=Recognizing+HP-12C+Variants) |
| HP 12c Prestige | 2006 | Platinum internals, gold styling; made in Brazil | [Tangentsoft](https://tangentsoft.com/rpn/wiki?name=Recognizing+HP-12C+Variants) |
| Platinum 25th Anniversary and later | 2006–2008 | Silver-and-black design; battery changes | [Tangentsoft](https://tangentsoft.com/rpn/wiki?name=Recognizing+HP-12C+Variants) |
| HP-12C ARM (v1) | 2008 | Original Nut firmware emulated on an ARM7 processor | [Tangentsoft](https://tangentsoft.com/rpn/wiki?name=Recognizing+HP-12C+Variants), [Brouhaha](http://www.brouhaha.com/~eric/hpcalc/voyager/variants.html) |
| HP-12C 30th Anniversary | 2011 | ARM v1 internals; firmware 2009-07-02 | [Tangentsoft](https://tangentsoft.com/rpn/wiki?name=Recognizing+HP-12C+Variants) |
| HP-12C ARM (v2) | 2015 | ARM Cortex-M4; firmware 2015-01-08 | [Tangentsoft](https://tangentsoft.com/rpn/wiki?name=Recognizing+HP-12C+Variants) |
| HP-12C "Euro" | 2022 | Made under license; firmware 2015-01-30 | [Tangentsoft](https://tangentsoft.com/rpn/wiki?name=Recognizing+HP-12C+Variants) |

Platinum models have more memory than the HP-12C: one survey lists 30
registers and 400 program steps for the Platinum
([Giorgi](https://gioorgi.com/2025/hp12c/)), not confirmed against an HP manual.

## Gaps

- The Platinum's memory and precision are not yet confirmed from its HP user's guide.

[Home](Home.md)
