# Numbers and display

## Arithmetic

- JavaScript numbers are IEEE 754 double-precision (64-bit binary) values
  ([MDN: Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)). JavaScript has no extended-precision (80-bit)
  type, so double is the working precision.
- Double gives about 15–17 significant decimal digits and exact integers up to
  9,007,199,254,740,991 (2⁵³ − 1).
- Arbitrary-size integers are available separately as
  [`BigInt`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt).

### Base-ten arithmetic

Many calculators use base-ten (decimal) arithmetic internally. Binary doubles
can't represent many decimal fractions exactly: in JavaScript, `0.1 + 0.2` is
`0.30000000000000004`. A calculator that emulates a decimal device may
therefore give different results from the device unless decimal arithmetic is
used.

## Standards

**Decision:** multiCalc adopts the IEEE floating-point standard,
[IEEE 754](https://en.wikipedia.org/wiki/IEEE_754), for all floating-point issues: special values,
rounding, and exceptions. Where IEEE gives definitions or recommendations,
those are followed.

Adopting IEEE 754 does not settle everything. These remain open: decimal
support, arbitrary precision (bignum), and base-ten behavior. IEEE 754 itself
defines decimal formats as well as binary ones (for example,
[decimal64](https://en.wikipedia.org/wiki/Decimal64_floating-point_format)).

IEEE 754 covers floating point only. Integer overflow behavior (saturation
or wraparound) is outside it; [ISO/IEC 10967](https://en.wikipedia.org/wiki/ISO/IEC_10967)
(Language Independent Arithmetic) is one standard that covers integer
arithmetic.

### Binary types

**Decision:** binary types are at least 64 bits, for both integers and floating
point. 32-bit types are not supported.

- **Floating point:** IEEE 754 binary64 (double), which is JavaScript's number
  type.
- **Integers:** 64-bit integers need `BigInt` in JavaScript, because ordinary
  numbers are exact only up to 2⁵³ − 1. `BigInt.asIntN(64, …)` and
  `BigInt.asUintN(64, …)` give signed and unsigned 64-bit wraparound.
- **Extended precision:** 80-bit
  [extended precision](https://en.wikipedia.org/wiki/Extended_precision) (often stored in 96 or 128
  bits) would be supported only if it fit naturally in JavaScript. It doesn't:
  JavaScript has no extended-precision type. It is therefore not supported.

Base-ten integers and base-ten floating point are open questions.

### Precision and accuracy

Both matter, and they are different:

- **Precision:** how many digits a value carries or displays.
- **Accuracy:** how close the result is to the true value.

A double carries about 15–17 significant digits, but a long calculation can be
accurate to far fewer. Showing more digits than are accurate is misleading.

### IEEE 754 in JavaScript

JavaScript numbers are IEEE 754 binary64 values, but JavaScript does not expose
everything IEEE 754 defines. Observed in Node 20:

| IEEE 754 feature | In JavaScript |
|---|---|
| Quiet NaN | Yes: `NaN` (`0/0`, `Math.sqrt(-1)`) |
| Signalling NaN (sNaN) | Not distinguishable in normal code; arithmetic turns it into a quiet NaN |
| +∞ and −∞ | Yes: `Infinity`, `-Infinity` |
| Signed zero (−0) | Yes |
| Subnormal numbers | Yes (smallest is about 5 × 10⁻³²⁴) |
| Round to nearest, ties to even (arithmetic) | Yes, always |
| Other rounding modes (toward zero, up, down) | No |
| Exception flags (invalid, divide by zero, overflow, underflow, inexact) | No |

Anything in the "No" rows would have to be built in multiCalc.

### Integer overflow

Integer math can handle overflow in different ways:

- **Saturation:** the result sticks at the largest or smallest value
  ([saturation arithmetic](https://en.wikipedia.org/wiki/Saturation_arithmetic)).
- **Wraparound (rollover):** the result wraps modulo the word size, signed or
  unsigned. JavaScript supports this for 64-bit and larger word sizes through
  `BigInt.asIntN` and `BigInt.asUintN`.

Which behavior applies is an open question. Both might be offered as separate
functions, for example a wrapping and a saturating version of integer
multiplication. Floating point is different: IEEE 754 defines its overflow
behavior.

## Complex numbers

Complex (imaginary) arithmetic is supported alongside standard real math.
JavaScript has no built-in complex type, so complex arithmetic needs a
maintained library or multiCalc's own functions.

**Decision** ([#59](https://github.com/tyohDeveloper/multiCalc/issues/59)): values are typed, each either real or
complex (option B below). Real values stay real, so real arithmetic is exactly
IEEE 754 binary64. A setting decides whether a real function may return a
complex result (such as `√(−1)` = `i`) or a NaN/error. An optional display
setting shows a complex value with a zero imaginary part as a real number.

Options considered:

| Option | How it works | Trade-offs |
|---|---|---|
| A. Everything complex | Every register and intermediate holds a complex value; when the imaginary part is 0, the display can show only the real part (perhaps as an option) | Uniform, but every real operation pays for complex handling, and `√(−1)` gives `i` instead of NaN unless a mode says otherwise |
| B. Typed values | Each value is real or complex. Real values stay real; a setting decides whether a real function may return a complex result (such as `√(−1)` = `i`) or a NaN/error | Real arithmetic stays exactly IEEE 754 binary64; only complex values pay for complex handling |
| C. Real only | No complex values | Not acceptable: complex math is required |

The HP-42S uses option B: values are real or complex, and its `CPXRES` and
`REALRES` modes decide whether real-number functions may return complex
results
([HP-42S Owner's Manual](https://archive.org/stream/hp-42s-owners-manual/HP-42s-Owners-Manual_djvu.txt)).
A complex value whose imaginary part becomes 0 stays complex there (for
example, `-1.0000 i0.0000`).

Option B was chosen because it keeps real arithmetic exact to the IEEE
decision, matches established calculator practice, and keeps the cost of
complex math on calculators that use it.

## Angles

**Decision:** angles are in radians or degrees. Degrees are decimal;
degrees-minutes-seconds is not supported. Whether gradians are needed is open
([#65](https://github.com/tyohDeveloper/multiCalc/issues/65)).

## Display

- **Rounding:** displayed values use round half to even. JavaScript's
  `toFixed` does not do this (it rounds `2.5` to `3`)
  ([MDN: toFixed](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toFixed)), but `Intl.NumberFormat` supports
  `roundingMode: "halfEven"`, which rounds `2.5` to `2` and `3.5` to `4`
  ([MDN: Intl.NumberFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat/NumberFormat)).
- **Variable precision:** the number of displayed digits is adjustable.
- **Display modes:** scientific, integer-like, and engineering displays are
  all possible. `Intl.NumberFormat` provides scientific and engineering
  notation and the localized number formats (US, Indian, EU, Swiss).

Rounding applies to the stored binary value, which is often not exactly the
decimal value typed. For example, `2.675` is stored slightly below 2.675, so
it rounds to `2.67` under any rounding rule.

## Function domains

Functions work on different kinds of values:

- **Floating point:** for example, sine.
- **Integer:** for example, modulo.
- **Hexadecimal and octal:** base-specific entry and display.
- **Character:** for example, character codes.

Other domains to consider:

- binary (base 2) and bitwise logic
- complex numbers
- fractions
- dates and times
- units of measure
- vectors, matrices, and lists
- statistics
- financial (time value of money)
- symbolic (CAS)
- strings

## Open questions

- Are base-ten integers and/or base-ten floating point supported, and is double enough, or do some calculators need decimal arithmetic (for
  example, through a maintained decimal library) to match base-ten devices? ([#29](https://github.com/tyohDeveloper/multiCalc/issues/29))
- Is the arithmetic precision a property of each calculator? ([#30](https://github.com/tyohDeveloper/multiCalc/issues/30))
- Which display modes does each calculator offer, and what does
  "integer-like" display mean exactly (fixed with zero decimals, or integer
  mode)? ([#31](https://github.com/tyohDeveloper/multiCalc/issues/31))
- Beyond the 64-bit minimum, which integer word sizes are offered, signed or
  unsigned, and is overflow saturated, wrapped, or offered both ways as
  separate functions? ([#32](https://github.com/tyohDeveloper/multiCalc/issues/32))
- Which of the other domains are in scope, and for which tier? ([#33](https://github.com/tyohDeveloper/multiCalc/issues/33))
- How are NaN, sNaN, infinities, and signed zero treated? ([#34](https://github.com/tyohDeveloper/multiCalc/issues/34))
- Are IEEE 754 exception flags and rounding modes needed? ([#35](https://github.com/tyohDeveloper/multiCalc/issues/35))
- What precision limits apply, and how are they shown? ([#36](https://github.com/tyohDeveloper/multiCalc/issues/36))
- Is arbitrary-precision (bignum) arithmetic supported? ([#37](https://github.com/tyohDeveloper/multiCalc/issues/37))
- Are gradians needed as an angle unit? ([#65](https://github.com/tyohDeveloper/multiCalc/issues/65))

[Home](Home.md)
