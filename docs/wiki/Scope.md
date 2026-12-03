# Scope

multiCalc makes the simple easy and directs the complex to other tools.

Calculators serve scientists, engineers, financial analysts, and auditors. At
some point a calculator covers about 95% of what's needed, and other tools are
much better for the rest. Users have Excel, Wolfram Alpha, R, programming
languages, conversational LLMs, and other tools. Overloading a calculator made
sense in the 1990s; it makes much less sense three decades later.

Enabling too much in a calculator can make the user's life worse. Sometimes a
spreadsheet or Wolfram Alpha is much less work than entering everything into a
calculator. Finding the boundary is a balancing act, and where it falls is not
yet known.

## Out of scope

- **Currency conversion:** like the unit-conversion apps, it isn't the point of
  the app.

## Questions to examine

These are questions to explore, not decisions.

### Where are the boundaries?

Tracked in [#63](https://github.com/tyohDeveloper/multiCalc/issues/63).

Candidates that might belong in another tool rather than the calculator:
matrix math, memory, user-defined functions, programming, and graphics.

Examples of the balance:

- **Two 12×12 matrices:** entering them into a calculator would be a
  nightmare. A spreadsheet or Wolfram Alpha is far less work.
- **A 4×4 transform:** might be a good fit for a calculator, but might also be
  the wrong way to do it.

### Should graphics be done here at all?

Tracked in [#66](https://github.com/tyohDeveloper/multiCalc/issues/66).

Nearly all of the tools users already have will do a better job of graphing
than any calculator. Calculators are the right tool for a great deal of work,
but much better graphing tools exist now than when the HP 42 and HP 48 came
out.

### What makes something belong in a calculator?

Possible considerations:

- **Entry burden:** how much the user must type before getting an answer.
- **Frequency:** how often the target users need it.
- **Review and audit:** whether the inputs and steps need to be visible and
  checkable later, which spreadsheets do better.
- **Fit:** whether it suits keys, a stack, and a small display.
- **Cost to simple use:** whether adding it clutters the calculator for
  everyone else.
- **Better tools:** whether a tool the user already has does it more easily.

### Effects on earlier goals

- The capability tiers list memory, programming, file I/O, and graphing as
  later features.
- Two target devices, the HP Prime G2 and TI-Nspire CX II CAS, are graphing
  and symbolic (CAS) calculators.
- The HP 12C's financial and statistics functions depend on registers
  ([HP 12C user's guide](https://literature.hpcalc.org/official/hp12c-ug-en.pdf)),
  and the HP 42 includes matrix functions.

### Pointing users elsewhere

- How, if at all, does a calculator direct the user to another tool?
  ([#64](https://github.com/tyohDeveloper/multiCalc/issues/64))

[Home](Home.md)
