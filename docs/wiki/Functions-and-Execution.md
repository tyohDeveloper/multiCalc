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

## Stack

**Decision** ([#39](https://github.com/tyohDeveloper/multiCalc/issues/39)):

- **HP-style RPN first:** HP-style calculators are a higher priority than
  infix calculators. The first implementation covers them, with the
  infrastructure in place to add infix later without major rework.
- **Four-level stack:** HP-style calculators have X, Y, Z, and T registers.
  The first implementation supports a four-element stack, including HP
  behavior such as the T value being duplicated when the stack drops.
- **Different stack models:** that T behavior would be unwanted in an infix
  calculator, so RPN and infix stacks differ. Infix calculators, and other RPN
  calculators, may need a larger stack than four entries.

## Function kinds

There are two kinds of function:

- **Stack functions:** take their inputs from the stack and push their results
  (push, pop, execute). Most functions are this kind.
- **Entry functions:** append to the input field instead of running. Character,
  digit, delete, and parenthesis keys are entry functions.

## Function definitions

Functions are data-defined, most likely in JSON files. Each function has:

- **Symbol:** a unique, language-independent key that identifies the function.
  Every calculator known so far is based on English (`en` or `en-us`), so English
  words are used, for example `cosine`. multiCalc is Unicode-based, so a Unicode
  character is used where one exists: `√`, not `sqrt`.
- **Labels:** localizable names, looked up through the localizations by the
  symbol. Short and long labels are common; a medium label might be useful but is
  doubtful. In `en`, `cosine` has the short label `COS` and the long label
  `COSINE`.
- **Description:** where possible, a link to Wikipedia or another common
  standard description (for example,
  [Sine and cosine](https://en.wikipedia.org/wiki/Sine_and_cosine)), not text
  written inside the application.
- **Implementation:** resolved through the symbol. A single binding file maps
  each executable symbol to the code that runs it; see
  [Calculator definition](Calculator-Definition.md#the-codedata-link) and
  [Implementation sources](#implementation-sources).
- **Stack effect:** how much of the stack it consumes and what it pushes back.
  The stack here is the RPN concept; infix calculators reuse the same concept.
- **Other effects:** some functions also refer to memory, other functions, the
  display, and so on.

## Implementation sources

The binding file maps a function's symbol to one of these:

1. **A calculator function:** another function defined in the calculator, by
   its name.
2. **A standard JavaScript function:** for example, addition, subtraction, and
   multiplication, or built-in `Math` functions.
3. **An application function:** a JavaScript function written for multiCalc,
   for operations JavaScript doesn't provide.

User-defined functions come later.

JavaScript's built-in coverage is broader than it might seem. For example, it
includes hyperbolic functions and their inverses
([`Math.sinh`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/sinh), `Math.cosh`, `Math.tanh`, `Math.asinh`,
`Math.acosh`, `Math.atanh`), so those can point to standard JavaScript.

### Illustrative example

This is an example, not a schema. Field names and structure are undecided.

```json
{
  "symbol": "cosine",
  "description": "https://en.wikipedia.org/wiki/Sine_and_cosine",
  "stack": { "consumes": 1, "pushes": 1 }
}
```

The code that runs it lives in the binding file, for example
`cosine` → `trig.cosine`. The labels live in the localizations, keyed by the
symbol, for example
`en`: `cosine` → short `COS`, long `COSINE`.

Stack behavior can be described in a Lisp-like way. This is an example of the
style, not a required notation. Addition on an RPN calculator, which takes the
X and Y registers and returns their sum:

```lisp
(push stack (+ (pop stack) (pop stack)))
```

## Open questions

- How are functions with several results shown on an infix calculator? ([#38](https://github.com/tyohDeveloper/multiCalc/issues/38))
- Which RPN-only concepts (such as last-x, roll, and swap) need infix
  equivalents, and which are simply absent from infix calculators? ([#40](https://github.com/tyohDeveloper/multiCalc/issues/40))
- How do functions report errors (such as division by zero or domain errors)
  consistently across entry styles? ([#41](https://github.com/tyohDeveloper/multiCalc/issues/41))
- How should look-alike Unicode characters be handled in symbols (for
  example, `−` minus versus `-` hyphen-minus, or `×` versus `x`)? ([#23](https://github.com/tyohDeveloper/multiCalc/issues/23))
- When popping order matters (subtraction, division, powers), how is the order
  stated in the stack effect? ([#24](https://github.com/tyohDeveloper/multiCalc/issues/24))
- Should description links point to the user's language edition where one
  exists, for example a non-English Wikipedia article? ([#25](https://github.com/tyohDeveloper/multiCalc/issues/25))
- How are effects on memory, other functions, and the display described? ([#26](https://github.com/tyohDeveloper/multiCalc/issues/26))
- Is a calculator-function reference resolved by symbol, and can references
  form loops? ([#42](https://github.com/tyohDeveloper/multiCalc/issues/42))
- How are entry functions described in the function schema? ([#81](https://github.com/tyohDeveloper/multiCalc/issues/81))

[Home](Home.md)
