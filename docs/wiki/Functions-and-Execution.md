# Functions and execution

A calculator executes functions. That is the core concept, whatever the entry
style.

## Described in RPN terms

Functions are described here in RPN (Reverse Polish Notation) terms, because
that is the owner's working model:

- Operands are entered first, onto a stack.
- A function takes its inputs from the stack and returns its results to it.
- A function is characterized by what it takes and what it gives back. For
  example, `+` takes two values (`y`, `x`) and returns one (`y + x`).

## Notation-neutral intent

RPN is the vocabulary for describing functions, not a limit on which calculators
can be built. Each description is expected to work for non-RPN (infix or
algebraic) calculators too. Those express the same functions differently, with
operator precedence, parentheses, and an `=` key in place of explicit stack
operations.

The working assumption is that a function's meaning (its inputs, results, and
behavior) is separate from how a particular calculator lets the user enter it.

## Open questions

- How are functions with several results shown on an infix calculator?
- Is the stack depth fixed per calculator (for example, four levels) or
  unlimited, and is that part of the calculator's definition?
- Which RPN-only concepts (such as last-x, roll, and swap) need infix
  equivalents, and which are simply absent from infix calculators?
- How do functions report errors (such as division by zero or domain errors)
  consistently across entry styles?

[Home](Home.md)
