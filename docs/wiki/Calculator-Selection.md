# Calculator selection

multiCalc offers multiple calculators, and the user can switch between them on
the fly. This is a medium-priority requirement (R13).

Each topic below gives the working direction, which is not yet a decision, and
the decision task for it.

## Remembering the choice

Where the browser allows persistent cookies, the selected calculator comes up
next time.

Decision task: is the selected calculator remembered between sessions, and
how? ([#83](https://github.com/tyohDeveloper/multiCalc/issues/83))

## Swapping calculators

Most likely all registers and memory are cleared when the calculator changes,
because their meaning may differ greatly between calculators. For example, the
HP-style four-level stack differs from an infix stack.

Decision task: are registers and memory cleared when the calculator changes?
([#84](https://github.com/tyohDeveloper/multiCalc/issues/84))

## Default calculator

The initial default is an HP-style calculator, loosely modeled on the HP 12C,
42S, or 48 series (to be decided). An infix calculator follows.

Decision task: which calculator is the initial default? ([#85](https://github.com/tyohDeveloper/multiCalc/issues/85))

## Choosing a calculator

Exemplar, not normative: a dropdown lists calculators in priority order, with a
separator between HP-style and infix calculators so the user can find the kind
they want.

Decision task: how does the user choose a calculator? ([#86](https://github.com/tyohDeveloper/multiCalc/issues/86))

## Which calculators

In rough order of likelihood:

1. Calculators moderately based on known devices (R11, R12).
2. Other calculators not based on those devices. Decision task: which
   calculators beyond the modeled devices are defined? ([#87](https://github.com/tyohDeveloper/multiCalc/issues/87))
3. Low probability: multiCalc's own calculators, whether RPN, infix,
   Lisp-style, or other experimental designs. Decision task: does multiCalc
   define its own calculators? ([#88](https://github.com/tyohDeveloper/multiCalc/issues/88))
4. Very low probability: calculators the user defines. Decision task: can
   users define their own calculators? ([#89](https://github.com/tyohDeveloper/multiCalc/issues/89))

[Home](Home.md)
