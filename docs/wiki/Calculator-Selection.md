# Calculator selection

multiCalc offers multiple calculators. The user can switch between them on the
fly. This is a medium-priority requirement (R13).

## Direction so far

These are working directions, not decisions. Each has a decision issue.

- **Remembered choice:** where the browser allows persistent cookies, the
  selected calculator comes up next time
  ([#83](https://github.com/tyohDeveloper/multiCalc/issues/83)).
- **Clearing on swap:** most likely all registers and memory are cleared when
  the calculator changes, because their meaning may differ greatly between
  calculators; for example, the HP-style four-level stack and an infix stack
  ([#84](https://github.com/tyohDeveloper/multiCalc/issues/84)).
- **Default order:** the initial default is an HP-style calculator, loosely
  modeled on the HP 12C, 42S, or 48 series (to be decided). An infix calculator
  follows ([#85](https://github.com/tyohDeveloper/multiCalc/issues/85)).

## Exemplar chooser

Exemplar, not normative: a dropdown lists calculators in priority order, with a
separator between HP-style and infix calculators so the user can find the kind
they want ([#86](https://github.com/tyohDeveloper/multiCalc/issues/86)).

## Which calculators

In rough order of likelihood:

1. Calculators moderately based on known devices (R11, R12).
2. Other calculators not based on those devices
   ([#87](https://github.com/tyohDeveloper/multiCalc/issues/87)).
3. Low probability: multiCalc's own calculators, whether RPN, infix,
   Lisp-style, or other experimental designs
   ([#88](https://github.com/tyohDeveloper/multiCalc/issues/88)).
4. Very low probability: calculators the user defines
   ([#89](https://github.com/tyohDeveloper/multiCalc/issues/89)).

## Open questions

- Is the selected calculator remembered between sessions, and how? ([#83](https://github.com/tyohDeveloper/multiCalc/issues/83))
- Are registers and memory cleared when the calculator changes? ([#84](https://github.com/tyohDeveloper/multiCalc/issues/84))
- Which calculator is the initial default? ([#85](https://github.com/tyohDeveloper/multiCalc/issues/85))
- How does the user choose a calculator? ([#86](https://github.com/tyohDeveloper/multiCalc/issues/86))
- Which calculators beyond the modeled devices are defined? ([#87](https://github.com/tyohDeveloper/multiCalc/issues/87))
- Does multiCalc define its own calculators? ([#88](https://github.com/tyohDeveloper/multiCalc/issues/88))
- Can users define their own calculators? ([#89](https://github.com/tyohDeveloper/multiCalc/issues/89))

[Home](Home.md)
