# Calculator definition

Related: [#45](https://github.com/tyohDeveloper/multiCalc/issues/45).

Most of a calculator is defined in data, not code. Data files describe the
functions, the keys, the key layout, and most of the calculator's appearance.
The application builds each calculator from these data structures at runtime.

## What is data-defined

- **Function library:** a fairly large library of functions, each completely
  defined in data (see [Functions and execution](Functions-and-Execution.md)).
  There may be hundreds of function files.
- **Keys:** each key lists the functions it supports in its unshifted and
  shifted states (see [Keys and keypad](Keys-and-Keypad.md)). Keys are one of
  two kinds:
  - **Function keys:** run a function that uses only the stack or operating
    registers.
  - **Shift keys:** change the global shift state.
- **Key layout:** the arrangement of keys on the keypad.
- **Appearance outside the keys:** likely data-defined, possibly almost all of
  it. The display is the least certain part.

## The code–data link

The only interface between data and code is the link from a library function
to the code that runs it.

That link could be direct, but an extra layer is likely better:

1. A function definition names its symbol (its unique key), for example
   `cosine`.
2. A single **binding file** maps each executable symbol to the name of the
   code that executes it, for example `cosine` → `trig.cosine`.

Why the extra layer:

- **Stable definitions:** function definitions stay constant over time. If
  the application's code changes, only the binding file is updated.
- **One place to keep in sync:** with hundreds of function files, keeping each
  one in step with the codebase could become intractable. A single binding
  file makes every data-to-code link visible in one place.

## File organization

**Decision:** while the project is in early development, each item has its own
file, so no single file becomes intractably large:

- **One file per function.** Function text strings are not in the function
  file; they are linked by symbol to the locale files.
- **One file per locale.** For example, `en`, then `en-us`, which cascades to
  `en` and holds only what differs, then `fr` for French, and so on. Languages
  are never mixed in one file.
- **One file per key.** Keys are already complex enough.
- **Rows reference keys, and the calculator references rows.** This may change
  if keys of different heights need a grid instead ([#53](https://github.com/tyohDeveloper/multiCalc/issues/53)), but the concept is
  the same: each level references the one below by symbol.
- **One binding file** for all symbol-to-code links.

Every function and key has its own unique symbol, so linking them is
straightforward. Whether the runtime loads each file separately or the files
are merged at build time is an optimization question ([#74](https://github.com/tyohDeveloper/multiCalc/issues/74)).

Draft schemas for each file kind are in [`docs/schemas/`](../schemas/README.md).

## Format

**Decision:** the data files are JSON. YAML was considered but lacks
enforceable structure.

**Decision** ([#72](https://github.com/tyohDeveloper/multiCalc/issues/72)): structure is enforced with
[JSON Schema](https://json-schema.org/specification). Each kind of definition
file (function, key, layout, and so on) has a schema. Files that don't match
their schema are malformed and are ignored, not fatal (R8). Which JSON Schema
version to use, and how schemas themselves are versioned, are still open.

## Runtime

The application is expected to be fast enough to build each calculator from
its data structures at runtime. If needed, a calculator could instead be
compiled into executable code.

## Open questions

- Is the display data-defined, and how much of it? ([#71](https://github.com/tyohDeveloper/multiCalc/issues/71))
- How are the schemas versioned, so older definition files can still be read
  or are safely ignored? ([#72](https://github.com/tyohDeveloper/multiCalc/issues/72))
- How is the binding file checked against the function definitions and the
  codebase, so that every symbol has a binding and every binding exists? ([#73](https://github.com/tyohDeveloper/multiCalc/issues/73))
- At what point, if any, would building at runtime be too slow, so that
  compiling is needed? ([#74](https://github.com/tyohDeveloper/multiCalc/issues/74))
- How are definition files named when symbols (such as `√` or `+`) aren't
  filename-friendly? ([#75](https://github.com/tyohDeveloper/multiCalc/issues/75))
- Do functions, keys, rows, and calculators share one symbol namespace? ([#76](https://github.com/tyohDeveloper/multiCalc/issues/76))
- Are shift-state names a fixed list, or open and declared per calculator? ([#77](https://github.com/tyohDeveloper/multiCalc/issues/77))

[Home](Home.md)
