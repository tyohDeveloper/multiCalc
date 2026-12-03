# Numbers and display

## Arithmetic

- JavaScript numbers are IEEE 754 double-precision (64-bit binary) values
  ([MDN: Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)).
- Double gives about 15–17 significant decimal digits and exact integers up to
  9,007,199,254,740,991 (2⁵³ − 1).
- Arbitrary-size integers are available separately as
  [`BigInt`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt).

### Base-ten arithmetic

Many calculators use base-ten (decimal) arithmetic internally; at least some HP
calculators do, for example the HP 48 series with 12 BCD digits
([Wikipedia: HP 48 series](https://en.wikipedia.org/wiki/HP_48_series)). Binary
doubles can't represent many decimal fractions exactly: in JavaScript,
`0.1 + 0.2` is `0.30000000000000004`.

**Decision** (#29): multiCalc does not use base-ten floating
point. IEEE 754 binary arithmetic is used for all floating-point functions,
above the behavior of any particular calculator. That gives the least
astonishment between calculators, even where an emulated device would have
computed in decimal.

## Standards

**Decision:** multiCalc adopts the IEEE floating-point standard,
[IEEE 754](https://en.wikipedia.org/wiki/IEEE_754), for all floating-point issues: special values,
rounding, and exceptions. Where IEEE gives definitions or recommendations,
those are followed.

IEEE 754 also defines decimal formats (for example,
[decimal64](https://en.wikipedia.org/wiki/Decimal64_floating-point_format));
multiCalc does not use them (see Base-ten arithmetic).

IEEE 754 covers floating point only. Integer overflow behavior (saturation
or wraparound) is outside it; [ISO/IEC 10967](https://en.wikipedia.org/wiki/ISO/IEC_10967)
(Language Independent Arithmetic) is one standard that covers integer
arithmetic.

### Binary types

**Decision:** binary types are 64 bits by default, for both integers and
floating point. Other integer word sizes (32, 16, 8, and 4 bits) might be
added at low priority. This replaces the
earlier decision that 32-bit types are not supported.

- **Floating point:** IEEE 754 binary64 (double), which is JavaScript's number
  type.
- **Integers:** 64-bit integers need `BigInt` in JavaScript, because ordinary
  numbers are exact only up to 2⁵³ − 1. `BigInt.asIntN(64, …)` and
  `BigInt.asUintN(64, …)` give signed and unsigned 64-bit wraparound.
- **Extended precision:** 80-bit
  [extended precision](https://en.wikipedia.org/wiki/Extended_precision) (often stored in 96 or 128
  bits) would be supported only if it fit naturally in JavaScript. It doesn't:
  JavaScript has no extended-precision type. It is therefore not supported.

### Precision and accuracy

Both matter, and they are different:

- **Precision:** how many digits a value carries or displays.
- **Accuracy:** how close the result is to the true value.

A long calculation can be accurate to far fewer digits than a double carries. Showing more digits than are accurate is misleading.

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

**Decision** (#35): IEEE 754 exception flags and the other rounding modes are
not needed. Arithmetic uses JavaScript's round to nearest, ties to even. An
invalid operation, division by zero, or overflow shows up in its result (NaN
or ±∞), and reporting it is error reporting (#41).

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

## Datatypes

**Decision:** four datatypes: real, complex (imaginary), integer, and
character. In order of importance:

1. **Real:** IEEE 754 binary64, including NaN and ±∞.
2. **Complex:** IEEE 754 binary64 real and imaginary parts, including NaN and
   ±∞.
3. **Signed integer:** 64 bits.
4. **Hexadecimal integer notation:** digits `0`–`9` and `a`–`f`.
5. **Character:** alphanumeric strings.
6. **Saturated integer:** 64 bits.

It's fine to start with the simpler datatypes in this order, but the
infrastructure must allow the later datatypes to be added without massive
refactoring.

### Type rules

- **Real in, real out,** with exceptions such as `√(−1)`, governed by the
  complex-results setting.
- **Complex in, complex out,** even when the imaginary part is zero.
- **Conversion** between real and complex will eventually be handled by
  softkeys.

### Special values

- NaN, +∞, −∞, and signed zero apply to real and complex floating point.
- **Result only:** they appear only as results. There is no way to enter
  them.
- **Signalling NaN** isn't needed unless programming is supported, which is
  unlikely.
- **Display** (decided, #34; amended by #41): the IEEE value appears inside the
  error message (Functions and execution wiki page). +∞ shows as ∞, −∞ as −∞,
  and NaN as a label from the locale file ("NaN" by default).
- **Signed zero** shows as 0; its sign is kept internally, so 1 ÷ −0 is still
  −∞.
- **Never stored:** a non-finite value (NaN, +∞, or −∞, including in either
  part of a complex value) is never pushed onto the stack or stored in memory.
  It can only be shown as the result of an operation. What happens to the
  stack when an operation produces one, and how the cause is reported, is
  error reporting (#41).

### Integers

**Decision** (#32): integers support signed and unsigned values, and
both wraparound (rollover) and saturated arithmetic. Word sizes are under
Binary types. Decimal and hexadecimal notation are
supported; octal seems unlikely.

### Characters

- **Unicode only here:** converting between an integer and a character, one
  character at a time, through UTF-8, UTF-16, or UTF-32, is possible but beyond
  the current requirements. It is the only place Unicode would be supported.
- **Font coverage:** as the Unicode Explorer showed, not every glyph is
  supported by the system font.

### Memory

Memory registers are a desired feature. Store and recall are the only
operations on them. More complex operations (for example, complex matrix
operations) would come only if matrices are ever supported, which is
unlikely.

## Complex numbers

Complex (imaginary) arithmetic is supported alongside standard real math.
JavaScript has no built-in complex type, so complex arithmetic needs a
maintained library or multiCalc's own functions.

**Decision** (#59): values are typed, each either real or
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

**Branch cuts** (decided, following established practice): complex functions
with branch cuts (√, logarithms, powers, and the inverse trig and hyperbolic
functions) follow Kahan's conventions, as C99 Annex G and Python's `cmath` do
([Kahan, Branch Cuts for Complex Elementary Functions](https://www.arithmazium.org/classroom/lib/Kahan_Branch_Cuts_for_Elementary_Functions.pdf);
[Python cmath](https://docs.python.org/3/library/cmath.html)). The sign of a
zero part chooses the side of the cut, so √(−4 + 0i) is 2i and √(−4 − 0i)
is −2i. This is why signed zero is kept internally even though it shows as 0.

## Angles

**Decision:** angles are in radians or decimal degrees, as a global setting for
real and complex values. Degrees-minutes-seconds is not supported. The angle
setting is not a datatype.

**How the setting works** (decided, #78; rewords "a display and data-entry
matter"): values are plain numbers, stored as entered, with no conversion at
entry or display. Angle functions read the setting: sin, cos, and tan take
their input in the current unit, and asin, acos, atan, and the angle of a
complex number return their result in it. Switching the setting changes no
displayed value. In degree mode, trigonometric functions reduce the input in
degrees before converting to radians, so sin 180° and cos 90° are exactly 0.

**Trigonometric functions:** circular (Euclidean) functions are supported
first, then hyperbolic functions.

**Solid angles** (3D) may be a future requirement; if ever supported, likely
steradians only (#82). Whether gradians are needed is open
(#65).

## Display

- **Rounding:** displayed values use round half to even. JavaScript's
  `toFixed` does not do this (it rounds `2.5` to `3`)
  ([MDN: toFixed](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toFixed)), but `Intl.NumberFormat` supports
  `roundingMode: "halfEven"`, which rounds `2.5` to `2` and `3.5` to `4`
  ([MDN: Intl.NumberFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat/NumberFormat)).
- **Variable precision:** the number of displayed digits is adjustable.
- **Display modes** (decided, #31): one shared set for real and complex
  values. **FIX n** shows n decimal places; **SCI n** is scientific notation
  with n decimals; **ENG n** is like SCI with the exponent a multiple of 3;
  **ALL** shows as many digits as the value needs. Integer-like display is
  FIX 0 (2.5 shows as 2 under round half to even); showing exact integers
  belongs to the integer datatype. Each calculator declares which modes it
  offers and its default. Precision limits per mode are left to #36.
  `Intl.NumberFormat` provides scientific and engineering notation and the
  localized number formats (US, Indian, EU, Swiss).

Rounding applies to the stored binary value, which is often not exactly the
decimal value typed. For example, `2.675` is stored slightly below 2.675, so
it rounds to `2.67` under any rounding rule.

## Near-exact results

**Decision** (#91): binary floating point leaves residues (in JavaScript,
`Math.sin(Math.PI)` is 1.2246467991473532e-16, because `Math.PI` is only the
nearest binary64 value to π). This is handled as follows:

- **Mainly a display matter.** Residues matter mostly for programming (for
  example, looping until a result equals 0), which isn't planned, so no
  tolerant comparisons are needed now.
- **Stored values follow IEEE 754 precision rules.**
- **Functions may snap to exact results.** A function may check its result
  against the known exact value and return that value when it is really close:
  sin(π) returns 0. An input within the last few bits of a special point also
  snaps. The risk, returning 0 for an input that differs from π only in its
  last bits, is accepted: "close enough" suits calculator users, as slide rules
  and analog computers built it in, and multiCalc isn't for work at the limits
  of precision.
- **Which functions snap** (decided, #92):
  - **sin, cos, and tan** snap where the exact value is representable: 0 and
    ±1 at multiples of π/2; ±½ at the π/6 points (sin) and π/3 points (cos);
    tan is 0 at multiples of π and ±1 at π/4 + kπ/2. Values such as √2/2 have
    no exact binary64 value and are not snapped.
  - **tan at π/2 + kπ** reports invalid input instead of a huge finite value.
  - **asin, acos, and atan** return the exact special angle for inputs of
    exactly 0, ±½, and ±1 (in degree mode, asin 0.5 is exactly 30).
  - **Complex results:** the real and imaginary parts snap separately to 0, 1,
    or −1.
  - **Not snapped:** +, −, ×, ÷, √, ∛, logarithms, exp, and powers, which are
    correctly rounded or already exact. Residues from chained steps, such as
    e^(ln 10) = 10.000000000000002, are left to the display.
  - **Tolerance:** within 4 units in the last place (ulps) of the input.
  - **Declared in each function's definition** (the `exactResults` field of the
    function schema), and always on.
  - **Practice followed:** degree mode works like the IEEE 754 recommended
    sinPi and cosPi functions (C23 `sinpi`, `cospi`), which reduce angles
    exactly ([IEEE Std 754-2008](https://pub.sergev.org/doc/ieee754-2008.pdf)).
- **Infix intermediates are not cleaned.** Residues near 1, 0, or −1 in the
  middle of an infix expression are handled only in the display of the final
  result, not corrected before the next operation. A function that already
  snaps its own result (such as sin(π)) does so exactly as on an RPN
  calculator.

## Function domains

A function's domain lists the datatypes it accepts (see Datatypes):
for example, sine accepts real and complex values, and modulo accepts
integers (#33).

Other kinds of values considered earlier (fractions, dates and times, units of
measure, vectors and matrices, statistics, financial, symbolic) are not
datatypes. Whether any of them belongs in a calculator is a scope question
(Scope).

## Open questions

- What precision limits apply, and how are they shown? (#36)
- Is arbitrary-precision (bignum) arithmetic supported? (#37)
- Is the character datatype a single character or a string? (#79)

[Home](Home.md)
