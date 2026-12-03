# Constants

Mathematical constants are functions, not keys. Each constant is a function
that takes nothing from the stack and pushes its value (in RPN terms, it
consumes 0 and pushes 1). Like any function, a constant can be assigned to a
key when a calculator wants one, but most constants won't have their own key.

## Selection

Which constants are defined is a task in
[#60](https://github.com/tyohDeveloper/multiCalc/issues/60). More constants
will be defined than any early calculator uses; a defined constant can be put
on a key later.

| Constant | Symbol | Approximate value | Selection |
|---|---|---|---|
| Pi | π | 3.14159 | Must have |
| Euler's number | e | 2.71828 | Must have |
| Imaginary unit | i | √−1 | Required; possibly through complex-number entry |
| Golden ratio | φ | 1.61803 | Possibly secondary |
| Square root of 2 | √2 | 1.41421 | Candidate |
| Euler–Mascheroni constant | γ | 0.577216 | Candidate |
| Square root of 3 | √3 | 1.73205 | Candidate |
| Natural logarithm of 2 | ln 2 | 0.693147 | Candidate |
| Tau | τ | 6.28319 | Candidate |
| Silver ratio | δₛ | 2.41421 | Candidate |
| Plastic number | ρ | 1.32472 | Candidate |
| Apéry's constant | ζ(3) | 1.20206 | Candidate |
| Catalan's constant | G | 0.915966 | Candidate |
| Feigenbaum constants | δ, α | 4.66920, 2.50291 | Candidate |
| Khinchin's constant | K | 2.68545 | Candidate |
| Glaisher–Kinkelin constant | A | 1.28243 | Candidate |
| Omega constant | Ω | 0.567143 | Candidate |
| Champernowne's constant | C₁₀ | 0.12345678910… | Candidate |
| Liouville's constant | L | 0.110001000… | Candidate |
| Chaitin's constant | Ω | (not computable) | Candidate; can't be a function that pushes a value |

Values are rounded for display; stored values use full binary64 precision.
Symbols are provisional ([#62](https://github.com/tyohDeveloper/multiCalc/issues/62)). The core and secondary tables below
give notes on each candidate.

## Core constants

| Constant | Symbol | Approximate value | Notes |
|---|---|---|---|
| Pi (Archimedes' constant) | π | 3.14159 | Circles and periodic functions |
| Euler's number (Napier's constant) | e | 2.71828 | Base of the natural logarithm |
| Imaginary unit | i | √−1 | Foundation of complex numbers |
| Golden ratio | φ | 1.61803 | φ² = φ + 1 |
| Square root of 2 (Pythagoras' constant) | √2 | 1.41421 | First number known to be irrational |
| Euler–Mascheroni constant | γ | 0.577216 | Irrationality unknown |

Several are linked by Euler's identity, e^(iπ) + 1 = 0.

## Secondary constants

| Constant | Symbol | Approximate value | Notes |
|---|---|---|---|
| Square root of 3 (Theodorus' constant) | √3 | 1.73205 | Equilateral triangles |
| Natural logarithm of 2 | ln 2 | 0.693147 | Halving, doubling, information theory |
| Tau | τ | 6.28319 | 2π |
| Silver ratio | δₛ | 2.41421 | 1 + √2 |
| Plastic number | ρ | 1.32472 | Real root of x³ = x + 1 |
| Apéry's constant | ζ(3) | 1.20206 | Sum of 1/n³; proven irrational |
| Catalan's constant | G | 0.915966 | Combinatorics and integrals |
| Feigenbaum constants | δ, α | 4.66920, 2.50291 | Chaos and bifurcation |
| Khinchin's constant | K | 2.68545 | Continued fractions |
| Glaisher–Kinkelin constant | A | 1.28243 | Products of powers |
| Omega constant | Ω | 0.567143 | Solves Ωe^Ω = 1 |
| Champernowne's constant | C₁₀ | 0.12345678910… | Standard example of a normal number |
| Liouville's constant | L | 0.110001000… | First number proven transcendental |
| Chaitin's constant | Ω | (not computable) | A halting probability; can be defined but not computed |

Values above are rounded for display; stored values use full binary64
precision.

## Notes

- **JavaScript built-ins:** `Math.PI`, `Math.E`, `Math.LN2`, `Math.LN10`,
  `Math.LOG2E`, `Math.LOG10E`, `Math.SQRT2`, and `Math.SQRT1_2` can be used
  directly. Others need values from a citable source.
- **Chaitin's constant** can't be a function that pushes a value, because it
  can't be computed. Its value also depends on the chosen machine encoding.
- **Champernowne's and Liouville's constants** are defined by their digit
  patterns; as doubles they keep only about 16 significant digits, like any
  other constant.

## Open questions

- Which well-known constants are defined? ([#60](https://github.com/tyohDeveloper/multiCalc/issues/60))
- Where do values come from (for example, OEIS), and how is each value's
  source recorded? ([#61](https://github.com/tyohDeveloper/multiCalc/issues/61))
- Which symbols are used, given likely clashes (for example, `e` and the
  exponent key `E`, `i` and an index variable, Ω for both omega and Chaitin's
  constant, δ for Feigenbaum and the silver ratio)? ([#62](https://github.com/tyohDeveloper/multiCalc/issues/62))

[Home](Home.md)
