# Scope

multiCalc makes the simple easy and directs the complex to other tools.

Calculators serve scientists, engineers, financial analysts, and auditors. At
some point a calculator covers about 95% of what's needed, and other tools are
much better for the rest. Users have spreadsheets, R, MATLAB, Wolfram Alpha,
conversational LLMs, and other tools (see [Better-suited tools](#better-suited-tools)). Overloading a calculator made
sense in the 1990s; it makes much less sense three decades later.

Enabling too much in a calculator can make the user's life worse. Sometimes a
spreadsheet or Wolfram Alpha is much less work than entering everything into a
calculator. Finding the boundary is a balancing act, and where it falls is not
yet known.

## Out of scope

- **Currency conversion:** like the unit-conversion apps, it isn't the point of
  the app.

## Better-suited tools

These are examples of tools that may be better suited to complex data and
math analysis than the advanced features of today's most advanced graphing
calculators. They are examples, not endorsements, and the list is open:

| Kind of tool | Examples |
|---|---|
| Spreadsheets | Excel, Google Sheets, LibreOffice Calc |
| Statistics and data analysis | R |
| Numerical computing | MATLAB, GNU Octave, Python with NumPy and SciPy, Julia |
| Symbolic math (CAS) | Wolfram Alpha, Mathematica, Maxima, SageMath |
| Graphing | Desmos, GeoGebra |
| Conversational LLMs | ChatGPT, Claude, Gemini, Perplexity, or whichever the user prefers |
| Notebooks | Jupyter |

There may still be cases where a calculator is the right place for some of
these things. Those details need to be examined in more depth.

## The fuzzy boundary

Tracked in [#63](https://github.com/tyohDeveloper/multiCalc/issues/63).

The goal is to keep calculators focused on what they do best, and to encourage
users to adopt more suitable tools where a calculator is no longer the best way
to meet their needs. Identifying that boundary is necessary, even though it is
fuzzy. There are no answers yet.

- **Observation:** people have used an HP 12C for hours and got the results
  they needed. Whether they relied on memory (registers) is not known, and is
  worth finding out ([#69](https://github.com/tyohDeveloper/multiCalc/issues/69)).

### Between calculators and other tools

There is an in-between space where a calculator and a more capable tool might
overlap, such as importing and exporting `.xlsx` or `.csv` files. That seems
unlikely, but the space should stay open for examination ([#70](https://github.com/tyohDeveloper/multiCalc/issues/70)).

## Current status of suspect features

Matrix math, graphing, and programming are currently suspect. They remain
possible functions, possibly unlikely ones. Eventually the scope questions
below need answers.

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

### User effort and quality of result

Tracked in [#67](https://github.com/tyohDeveloper/multiCalc/issues/67).

The question for each feature is user effort against the quality of the
result.

- **High school final:** doing all of that on a calculator would take too much
  of the student's time, and most likely isn't what the exam is testing.
- **Engineers, scientists, and auditors:** other tools are more likely to be
  used.

### Device emulations

Tracked in [#68](https://github.com/tyohDeveloper/multiCalc/issues/68).

If and when HP 42, HP 48, HP Prime G2, or TI-Nspire CX II CAS calculators are
created, their matrix, graphing, and programming functions might be useless to
the user. Whether emulations include them is a question to examine.

### What makes something belong in a calculator?

Possible considerations, all forms of user effort and quality of result:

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
