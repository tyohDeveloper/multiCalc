# multiCalc wiki

Concepts, background, and working notes for multiCalc. This wiki is kept in the
repository so it has version history and is reviewed through pull requests
alongside the code and requirements.

The project is in pre-development: these pages hold concepts, aspirations, open
questions, and early decisions. They are not designs, and early decisions may still
change as requirements develop.

The shared engineering standards are not finished and are not adopted yet;
see the [standards pointer in the README](https://github.com/tyohDeveloper/multiCalc#engineering-standards).
They will be brought over at the appropriate time.

## Pages

- [Scope](Scope.md): what multiCalc does and what it directs to other tools.
- [Purpose and targets](Purpose-and-Targets.md): what multiCalc is for and where calculators run.
- [Data and persistence](Data-and-Persistence.md): local-only data and tolerance of bad files.
- [Capability tiers](Capability-Tiers.md): basic calculators now, advanced features later.
- [Calculator definition](Calculator-Definition.md): calculators defined in data, and the single code–data binding file.
- [Functions and execution](Functions-and-Execution.md): functions described in RPN terms, intended for infix too.
- [Keys and keypad](Keys-and-Keypad.md): key functions, shift states, softkeys, and key shapes.
- [Numbers and display](Numbers-and-Display.md): arithmetic, rounding, display modes, and function domains.
- [Calculator selection](Calculator-Selection.md): multiple calculators and switching between them.
- [Constants](Constants.md): mathematical constants as functions that push a value.
- [Localization](Localization.md): language, numeric, date, and time.
- [Device emulation](Device-Emulation.md): long-term device goals and their open questions.

## Related

- [Documentation site](https://tyohdeveloper.github.io/multiCalc/): the published docs on GitHub Pages.
- [README](https://github.com/tyohDeveloper/multiCalc#readme)
- [Requirements](../requirements/README.md): aspirations now; requirements as they develop.
- Original draft requirements: issue [#5](https://github.com/tyohDeveloper/multiCalc/issues/5) (closed).
