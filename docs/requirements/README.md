# Requirements

This directory will hold multiCalc's requirements as they develop. It is
intentionally almost empty: requirements are discovered through the process,
not written up front.

Aspirations are not commitments. The first draft requirements were collected
in [issue #5](https://github.com/tyohDeveloper/multiCalc/issues/5), now closed. New requirements are proposed in their own
issues and move to the Requirements section below only after they are
discussed and agreed on.

## Requirements

Agreed requirements. Numbers match the drafts in issue #5.

- **R1. Rapid creation:** it is fast to create new web calculators from a
  description or definition, instead of building each one from scratch.
- **R2. Single standalone file:** the primary deliverable is a single,
  standalone HTML5 file that runs in a modern browser with no server, install,
  or network connection.
- **R3. Native wrapping:** a calculator can be wrapped as a native app for
  iOS, macOS, Windows, and Android, and possibly Linux.
- **R4. Many devices:** where possible, a calculator runs on desktop browsers,
  tablets and phones of different sizes, and in the wrapped apps.
- **R5. No backend:** nothing is stored on a server.
- **R6. Local data:** any datastore is local to the user, so no authentication
  or authorization is needed.
- **R7. Download/upload persistence:** persistent data is saved and loaded by
  download/upload to and from the user's file system.
- **R8. Tolerance of bad data:** malformed or corrupt local files are ignored,
  not treated as fatal. The calculator keeps working and doesn't throw.
- **R9. Basic by default:** most calculators need only basic input,
  computation, and display.
- **R10. Advanced features only where they earn their place:** memory,
  programming, file I/O, and graphing are possible for advanced calculators
  only. Whether each is included depends on the scope questions
  ([#63](https://github.com/tyohDeveloper/multiCalc/issues/63)): user effort
  against quality of result, and whether another tool does it better.
- **R11. Device-modeled calculators:** over time, calculators modeled on the
  HP Prime G2, TI-Nspire CX II CAS, HP 42 series, and HP 12 series. How
  faithful each is ([#6](https://github.com/tyohDeveloper/multiCalc/issues/6)), and which of their features are included
  ([#68](https://github.com/tyohDeveloper/multiCalc/issues/68)), depend on the emulation and scope questions.
- **R12. More devices:** other major manufacturers and models may be added.

## Aspirations

- Creating a new calculator should be fast.
- A calculator should run anywhere a modern browser runs, from a single file.
- The same calculator should be able to become a native app.
- A user's data should stay with the user.
- Bad data should never break a calculator.
- Simple calculators should stay simple; advanced features should be added only
  when a calculator needs them.
- Over time, multiCalc should be able to represent well-known calculators.

## Decisions

Decisions made so far. Each will be reflected in the requirements as they
develop.

- **IEEE 754 for floating point:** multiCalc adopts IEEE 754 for all
  floating-point issues (special values, rounding, exceptions). Decimal,
  bignum, and base-ten questions remain open. See
  [Numbers and display](../wiki/Numbers-and-Display.md#standards).
- **64-bit binary types:** integers and floating point are 64 bits by default;
  32-, 16-, 8-, and 4-bit integers are low priority. 80-bit extended precision
  is not supported, because it doesn't fit naturally in JavaScript.
- **Binary floating point above any device:** IEEE 754 binary arithmetic is
  used for all floating-point functions, above any particular calculator's
  behavior; no base-ten floating point ([#8](https://github.com/tyohDeveloper/multiCalc/issues/8), [#29](https://github.com/tyohDeveloper/multiCalc/issues/29), [#30](https://github.com/tyohDeveloper/multiCalc/issues/30)).
- **Datatypes, in order:** real; complex (both with NaN and ±∞, result only);
  signed integer; hexadecimal integer notation (`0`–`9`, `a`–`f`); character;
  saturated integer. Integers are signed or unsigned, with wraparound or
  saturation ([#32](https://github.com/tyohDeveloper/multiCalc/issues/32), [#33](https://github.com/tyohDeveloper/multiCalc/issues/33)). Infrastructure must allow later
  types without massive refactoring. See
  [Numbers and display](../wiki/Numbers-and-Display.md#datatypes).
- **Memory registers:** desired, with store and recall as the only operations.
- **Function kinds:** stack functions and entry functions (characters, digits,
  delete, parentheses append to the input field).
- **Key characters:** letter keys enter only `A`–`Z`; Unicode only through
  character conversion.
- **Shift names:** unshifted, shifted, black (under the key), alpha (lower
  right), magenta (top left), cyan (top right), green (top centered), plus
  sticky soft shifts that replace a softkey's whole set of functions. See
  [Keys and keypad](../wiki/Keys-and-Keypad.md#shift-names).
- **Shift behavior:** at most one sticky and one one-shot shift combine;
  keys with no function in a state are blank and disabled; the shift state is
  shown by the key face, a display indicator, and a tint, never color alone; and
  one-shot or sticky is set per shift in data. See
  [Keys and keypad](../wiki/Keys-and-Keypad.md#shift-decisions)
  ([#47](https://github.com/tyohDeveloper/multiCalc/issues/47), [#49](https://github.com/tyohDeveloper/multiCalc/issues/49), [#50](https://github.com/tyohDeveloper/multiCalc/issues/50), [#51](https://github.com/tyohDeveloper/multiCalc/issues/51)).
- **Black shift and numeric function:** the black shift is an ordinary shift
  with its legend centered under the key; the numeric function is the character a
  key adds during number entry, not a shift state. See
  [Keys and keypad](../wiki/Keys-and-Keypad.md#shift-decisions) ([#48](https://github.com/tyohDeveloper/multiCalc/issues/48)).
- **Constants are functions:** each constant is a function that pushes its
  value (consumes 0, pushes 1), assignable to a key if wanted. See
  [Constants](../wiki/Constants.md).
- **Typed real and complex values:** each value is real or complex; a setting
  decides whether real functions may return complex results; complex values
  with a zero imaginary part can optionally display as real. See
  [Numbers and display](../wiki/Numbers-and-Display.md#complex-numbers)
  ([#59](https://github.com/tyohDeveloper/multiCalc/issues/59)).
- **Angles:** radians or decimal degrees; degrees-minutes-seconds is not
  supported. See [Numbers and display](../wiki/Numbers-and-Display.md#angles).
- **Memory-dependent statistics wait for memory:** sum, product, mean, median,
  and standard deviation. See [Capability tiers](../wiki/Capability-Tiers.md).
- **Currency conversion is out of scope.** See [Scope](../wiki/Scope.md).
- **JSON definitions:** calculator definitions (functions, keys, layout) are
  JSON files, with structure enforced by JSON Schema; files that fail their
  schema are ignored (R8). See [Calculator definition](../wiki/Calculator-Definition.md#format).
- **One file per item:** one file per function, locale, and key; rows
  reference keys and calculators reference rows; one binding file. See
  [Calculator definition](../wiki/Calculator-Definition.md#file-organization).
- **HP-style RPN first, four-level stack:** HP-style calculators (X, Y, Z, T,
  with HP stack behavior) come before infix; infix uses a different stack
  model, added later without major rework ([#39](https://github.com/tyohDeveloper/multiCalc/issues/39)).
- **Trigonometric order:** circular (Euclidean) functions, then hyperbolic.

## Open questions

These are questions, not requirements. Each answer may become a requirement
once it is agreed on.

### General

- [#63](https://github.com/tyohDeveloper/multiCalc/issues/63): Where are the boundaries between multiCalc and other tools? (to examine)
- [#64](https://github.com/tyohDeveloper/multiCalc/issues/64): How does a calculator direct the user to another tool?
- [#66](https://github.com/tyohDeveloper/multiCalc/issues/66): Should multiCalc do graphics at all? (to examine)
- [#67](https://github.com/tyohDeveloper/multiCalc/issues/67): Is user effort against quality of result the boundary test? (to examine)
- [#68](https://github.com/tyohDeveloper/multiCalc/issues/68): Do device emulations include matrix, graphing, and programming functions? (to examine)
- [#69](https://github.com/tyohDeveloper/multiCalc/issues/69): How do long HP 12C sessions use memory? (to examine)
- [#70](https://github.com/tyohDeveloper/multiCalc/issues/70): The space between calculators and other tools (to examine)
- [#45](https://github.com/tyohDeveloper/multiCalc/issues/45): What does a calculator definition look like, and who writes it?
- [#46](https://github.com/tyohDeveloper/multiCalc/issues/46): What accessibility requirements apply?

### Targets and platforms

See the [Purpose and targets](../wiki/Purpose-and-Targets.md) wiki page.

- [#43](https://github.com/tyohDeveloper/multiCalc/issues/43): Which browsers and minimum screen sizes are supported?
- [#44](https://github.com/tyohDeveloper/multiCalc/issues/44): Which wrapping approach and app stores are in scope, and when?

### Data and persistence

See the [Data and persistence](../wiki/Data-and-Persistence.md) wiki page.

- [#27](https://github.com/tyohDeveloper/multiCalc/issues/27): Should users be told when a file is ignored?
- [#28](https://github.com/tyohDeveloper/multiCalc/issues/28): Can browser storage be used as a cache alongside download/upload?

### Keys and keypad

See the [Keys and keypad](../wiki/Keys-and-Keypad.md) wiki page.

- [#52](https://github.com/tyohDeveloper/multiCalc/issues/52): Does alpha entry go to the X register or a separate alpha register?
- [#53](https://github.com/tyohDeveloper/multiCalc/issues/53): How are key shapes and positions described in data?
- [#80](https://github.com/tyohDeveloper/multiCalc/issues/80): Can the user type with the device keyboard and use copy and paste?
- [#54](https://github.com/tyohDeveloper/multiCalc/issues/54): Where does the plain shifted legend appear?
- [#55](https://github.com/tyohDeveloper/multiCalc/issues/55): Which shifts does a soft shift replace?
- [#56](https://github.com/tyohDeveloper/multiCalc/issues/56): Which soft-shift sets are there?
- [#57](https://github.com/tyohDeveloper/multiCalc/issues/57): How does the user move between soft-shift sets?
- [#58](https://github.com/tyohDeveloper/multiCalc/issues/58): How does the key face show the function that will run?

### Numbers and display

See the [Numbers and display](../wiki/Numbers-and-Display.md) wiki page.

- [#31](https://github.com/tyohDeveloper/multiCalc/issues/31): Which display modes does each calculator offer?
- [#34](https://github.com/tyohDeveloper/multiCalc/issues/34): How are NaN, sNaN, infinities, and signed zero treated?
- [#35](https://github.com/tyohDeveloper/multiCalc/issues/35): Are IEEE 754 exception flags and rounding modes needed?
- [#36](https://github.com/tyohDeveloper/multiCalc/issues/36): What precision limits apply, and how are they shown?
- [#37](https://github.com/tyohDeveloper/multiCalc/issues/37): Is arbitrary-precision (bignum) arithmetic supported?
- [#78](https://github.com/tyohDeveloper/multiCalc/issues/78): How does the angle setting work as a display and entry matter?
- [#79](https://github.com/tyohDeveloper/multiCalc/issues/79): Is the character datatype a single character or a string?
- [#65](https://github.com/tyohDeveloper/multiCalc/issues/65): Are gradians needed as an angle unit?

### Low priority

Questions that are unlikely to become requirements. They are kept so they are
not lost.

- [#82](https://github.com/tyohDeveloper/multiCalc/issues/82): Are solid angles (3D) and their functions supported in the future? If ever, steradians only; other units are even less likely.

### Constants

See the [Constants](../wiki/Constants.md) wiki page.

- [#60](https://github.com/tyohDeveloper/multiCalc/issues/60): Select which well-known constants are defined (task). π and e are must-have; i is required, possibly through complex entry; φ is possibly secondary.
- [#61](https://github.com/tyohDeveloper/multiCalc/issues/61): Where do constant values come from, and how is the source recorded?
- [#62](https://github.com/tyohDeveloper/multiCalc/issues/62): Which symbols do constants use, given clashes?

Constant selection ([#60](https://github.com/tyohDeveloper/multiCalc/issues/60)). Values are rounded for
display; stored values use full binary64 precision. Symbols are provisional
([#62](https://github.com/tyohDeveloper/multiCalc/issues/62)).

| Constant | Symbol | Approximate value | Selection |
|---|---|---|---|
| Pi | π | 3.14159 | Must have |
| Euler's number | e | 2.71828 | Must have |
| Imaginary unit | i | √−1 | Required; possibly through complex entry |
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


### Localization

See the [Localization](../wiki/Localization.md) wiki page.

- [#18](https://github.com/tyohDeveloper/multiCalc/issues/18): How are localizations added or changed?
- [#19](https://github.com/tyohDeveloper/multiCalc/issues/19): Is the number format independent of the language?
- [#20](https://github.com/tyohDeveloper/multiCalc/issues/20): Does number entry follow the number format, or only display?
- [#21](https://github.com/tyohDeveloper/multiCalc/issues/21): How do device settings interact with the user's locale?
- [#22](https://github.com/tyohDeveloper/multiCalc/issues/22): Which date and time features do calculators need?

### Calculator definition

See the [Calculator definition](../wiki/Calculator-Definition.md) wiki page.

- [#71](https://github.com/tyohDeveloper/multiCalc/issues/71): Is the display data-defined, and how much of it?
- [#72](https://github.com/tyohDeveloper/multiCalc/issues/72): How are the JSON Schemas versioned?
- [#73](https://github.com/tyohDeveloper/multiCalc/issues/73): How is the binding file kept in sync with definitions and code?
- [#74](https://github.com/tyohDeveloper/multiCalc/issues/74): When, if ever, should calculators be compiled instead of built at runtime?
- [#75](https://github.com/tyohDeveloper/multiCalc/issues/75): How are definition files named when symbols aren't filename-friendly?
- [#76](https://github.com/tyohDeveloper/multiCalc/issues/76): Do functions, keys, rows, and calculators share one symbol namespace?
- [#77](https://github.com/tyohDeveloper/multiCalc/issues/77): Are shift-state names a fixed list or open?

### Function definitions

See the [Functions and execution](../wiki/Functions-and-Execution.md) wiki page.

- [#23](https://github.com/tyohDeveloper/multiCalc/issues/23): How are look-alike Unicode characters handled in function symbols?
- [#24](https://github.com/tyohDeveloper/multiCalc/issues/24): How is operand order stated in a function's stack effect?
- [#25](https://github.com/tyohDeveloper/multiCalc/issues/25): Should function description links follow the user's language?
- [#26](https://github.com/tyohDeveloper/multiCalc/issues/26): How are effects on memory, other functions, and the display described?
- [#81](https://github.com/tyohDeveloper/multiCalc/issues/81): How are entry functions described in the function schema?
- [#38](https://github.com/tyohDeveloper/multiCalc/issues/38): How are functions with several results shown on an infix calculator?
- [#40](https://github.com/tyohDeveloper/multiCalc/issues/40): Which RPN-only concepts need infix equivalents?
- [#41](https://github.com/tyohDeveloper/multiCalc/issues/41): How do functions report errors consistently across entry styles?
- [#42](https://github.com/tyohDeveloper/multiCalc/issues/42): How are calculator-function references resolved, and can they loop?

### Device emulation

See the [Device emulation](../wiki/Device-Emulation.md) wiki page.

- [#6](https://github.com/tyohDeveloper/multiCalc/issues/6): Emulation fidelity: faithful emulation or device-inspired?
- [#7](https://github.com/tyohDeveloper/multiCalc/issues/7): Emulation approach: original firmware or clean-room reimplementation?
- [#9](https://github.com/tyohDeveloper/multiCalc/issues/9): Keyboard and display: faithful layout or adaptive layout?
- [#10](https://github.com/tyohDeveloper/multiCalc/issues/10): Which model variants are in scope for each device family?
- [#11](https://github.com/tyohDeveloper/multiCalc/issues/11): Program and data compatibility with real devices
- [#12](https://github.com/tyohDeveloper/multiCalc/issues/12): Naming and visual likeness of emulated devices

## Where the discussion happens

- Concepts and background: [wiki](../wiki/Home.md).
- Scope: [Scope](../wiki/Scope.md) wiki page; issues labeled `scope`.
- Data and persistence: [Data and persistence](../wiki/Data-and-Persistence.md) wiki page; issues labeled `persistence`.
- Keys and keypad: [Keys and keypad](../wiki/Keys-and-Keypad.md) wiki page; issues labeled `keypad`.
- Numbers and display: [Numbers and display](../wiki/Numbers-and-Display.md) wiki page; issues labeled `numerics`.
- Constants: [Constants](../wiki/Constants.md) wiki page; issues labeled `constants`.
- Localization: [Localization](../wiki/Localization.md) wiki page; issues labeled `localization`.
- Calculator definition: [Calculator definition](../wiki/Calculator-Definition.md) wiki page; issues labeled `definitions`.
- Function definitions: [Functions and execution](../wiki/Functions-and-Execution.md) wiki page; issues labeled `functions`.
- Original draft requirements: issue [#5](https://github.com/tyohDeveloper/multiCalc/issues/5) (closed).
- Open questions and decisions: issues labeled `question` and `decision`.
- Device emulation: [Device emulation](../wiki/Device-Emulation.md) wiki page; issues labeled `emulation`.
