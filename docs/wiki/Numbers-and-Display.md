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

- Is double enough, or do some calculators need decimal arithmetic (for
  example, through a maintained decimal library) to match base-ten devices? ([#29](https://github.com/tyohDeveloper/multiCalc/issues/29))
- Is the arithmetic precision a property of each calculator? ([#30](https://github.com/tyohDeveloper/multiCalc/issues/30))
- Which display modes does each calculator offer, and what does
  "integer-like" display mean exactly (fixed with zero decimals, or integer
  mode)? ([#31](https://github.com/tyohDeveloper/multiCalc/issues/31))
- Do integer, hexadecimal, and octal functions use a fixed word size (for
  example, 32 or 64 bits) and signed or unsigned values, or `BigInt`? ([#32](https://github.com/tyohDeveloper/multiCalc/issues/32))
- Which of the other domains are in scope, and for which tier? ([#33](https://github.com/tyohDeveloper/multiCalc/issues/33))

[Home](Home.md)
