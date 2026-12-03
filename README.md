# multiCalc

Tools for rapidly creating web calculators.

> Status: pre-development. This repository currently holds concepts,
> [requirements](docs/requirements/README.md), and documentation only. No code
> or architecture has been committed yet; both will follow the shared
> [engineering standards](https://github.com/tyohDeveloper/engineering-standards) once those are ready.

## Purpose

multiCalc exists to make building a new calculator fast. A calculator should be
something you describe and assemble, not something you build from scratch each
time.

## Targets

- **Primary:** a single, standalone HTML5 file that runs in a modern browser
  with no server, no install, and no network connection.
- **Wrapped:** the same calculator may be wrapped as a native app for iOS,
  macOS, Windows, and Android, and possibly Linux.
- **Hardware:** where possible, each calculator should run across desktop
  browsers, tablets and phones of different sizes, and the wrapped desktop and
  mobile apps.

## Data and persistence

- No backend. Nothing is stored on a server.
- Any datastore a calculator needs (memory, programs, settings) is local to the
  user. Because data never leaves the user's device, no authentication or
  authorization is needed.
- The preferred persistence method is download/upload to and from the user's
  own file system.
- **Tolerant of bad data:** malformed or corrupt local files are ignored, not
  treated as fatal. A calculator must keep working, and must not throw, when it
  is given data it can't read.

## Capability tiers

Most calculators need only basic input, computation, and display. Advanced
capabilities are needed only by the most advanced calculators and will be
implemented later:

- internal memory
- programming
- file input/output
- graphing

## Long-term goals

Eventually, calculators modeled on well-known devices will be supported,
including:

- HP Prime G2
- TI-Nspire CX II CAS
- HP 42 series
- HP 12 series

Other major manufacturers and models may be added.

Product names are trademarks of their respective owners. multiCalc is not
affiliated with or endorsed by them.

## Documentation

- [Documentation site](https://tyohdeveloper.github.io/multiCalc/): the published docs on GitHub Pages.
- [Requirements](docs/requirements/README.md): aspirations now; requirements as they develop.
- [Wiki](docs/wiki/Home.md): concepts, background, and open questions.
- [Schemas](docs/schemas/README.md): draft JSON Schemas for data-defined calculators.

### Wiki structure

The wiki lives in [`docs/wiki/`](docs/wiki/Home.md), starting from its Home page:

| Page | Covers |
|---|---|
| [Scope](docs/wiki/Scope.md) | What multiCalc does and what it directs to other tools |
| [Purpose and targets](docs/wiki/Purpose-and-Targets.md) | What multiCalc is for and where calculators run |
| [Data and persistence](docs/wiki/Data-and-Persistence.md) | Local-only data, download/upload, tolerance of bad files |
| [Capability tiers](docs/wiki/Capability-Tiers.md) | Basic calculators now; memory, programming, file I/O, graphing later |
| [Calculator definition](docs/wiki/Calculator-Definition.md) | Calculators defined in data, and the single code–data binding file |
| [Functions and execution](docs/wiki/Functions-and-Execution.md) | Function definitions, described in RPN terms and intended for infix too |
| [Keys and keypad](docs/wiki/Keys-and-Keypad.md) | Key functions, shift states, softkeys, and key shapes |
| [Numbers and display](docs/wiki/Numbers-and-Display.md) | Arithmetic precision, complex numbers, angles, rounding, display modes, and function domains |
| [Calculator selection](docs/wiki/Calculator-Selection.md) | Multiple calculators, switching between them, and the default order |
| [Constants](docs/wiki/Constants.md) | Mathematical constants as functions that push a value |
| [Localization](docs/wiki/Localization.md) | Language, numeric, date, and time localization |
| [Device emulation](docs/wiki/Device-Emulation.md) | Long-term device goals, open questions, and research |

Most pages end with open questions, linked to issues where one has been opened.

## Engineering standards

multiCalc will follow the shared
[engineering standards](https://github.com/tyohDeveloper/engineering-standards). They are still
evolving, so multiCalc has **not adopted them yet**: this is a pointer only.
No version is pinned, and no adoption record or checks are in the repository.
The standards are not yet finished. They will be brought over at the
appropriate time, in a later, separate change.

## Contributing

multiCalc is in its pre-development phase. Contributions are welcome in these
areas:

- **Accepted now:** concepts, requirements, documentation, and wiki material.
- **Not yet:** code and large architectural changes. These wait until the
  shared engineering standards are ready.

How to contribute:

1. Open an issue that describes the problem or proposal before starting
   significant work.
2. Keep each issue, branch, and pull request scoped to one topic.
3. Write short, imperative commit messages, for example `docs: add glossary`.
4. Make sure any requirement keeps the core constraints: a standalone HTML5
   file, no backend, local-only data, and tolerance of malformed files.

By contributing, you agree that your contributions are licensed under the
project's MIT License.

## License

multiCalc is released under the [MIT License](LICENSE).
