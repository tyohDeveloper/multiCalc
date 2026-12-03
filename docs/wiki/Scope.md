# Scope

multiCalc makes the simple easy and directs the complex to other tools.

Calculators aren't needed for everything: a computer can do most of it.
Calculators serve scientists, engineers, financial analysts, and auditors.
Complex work can go to tools built for it, such as Wolfram Alpha, programming
languages, spreadsheets like Excel, and conversational LLMs.

## Out of scope

- **Currency conversion:** like the unit-conversion apps, it isn't the point of
  the app.

## Where the boundary falls (open, [#63](https://github.com/tyohDeveloper/multiCalc/issues/63))

Features that might be directed to other tools instead of built in: matrix
math, memory, user-defined functions, programming, and graphics.

This conflicts with earlier goals: the capability tiers list memory,
programming, and graphing as later features, and two target devices (HP Prime
G2 and TI-Nspire CX II CAS) are graphing and symbolic (CAS) calculators.

| Option | In multiCalc | Directed to other tools | Effect on device goals |
|---|---|---|---|
| A. Full tiers | Everything in the capability tiers, eventually | Little | All four devices can be fully emulated; very large scope |
| B. Keystroke calculator only | Functions, stack, modes, constants, complex, number bases | Memory, statistics, programming, matrices, graphing, CAS | HP 12C financial and statistics functions can't work, because they depend on registers |
| C. Hybrid | B, plus small register memory (storage registers, statistics accumulation, financial registers) and later, possibly, short keystroke programs | Matrices, graphing, CAS, user-defined functions, general programming, file I/O beyond saving state | HP 12C and most of the HP 42 work; HP Prime G2 and TI-Nspire CX II CAS become "inspired by" keypads, not emulations |

**Recommendation:** option C. The target users rely on register-based work:
the HP 12C keeps its time-value-of-money values in financial registers, and
its statistics use accumulation registers
([HP 12C user's guide](https://literature.hpcalc.org/official/hp12c-ug-en.pdf)).
Dropping all memory would rule out a target device and a target audience.
Matrices, graphing, and CAS are where other tools are clearly better.

## Open questions

- Which option sets the boundary? ([#63](https://github.com/tyohDeveloper/multiCalc/issues/63))
- How does a calculator direct the user to another tool: a help note, a
  link, or nothing? ([#64](https://github.com/tyohDeveloper/multiCalc/issues/64))
- If option C is chosen, what happens to the HP Prime G2 and TI-Nspire CX II
  CAS goals, and to HP 42 matrix functions? ([#63](https://github.com/tyohDeveloper/multiCalc/issues/63))

[Home](Home.md)
