# multiCalc

Tools for rapidly creating web calculators.

> Status: pre-development. See Contributing for what is
> accepted now.

## Documentation

- [Documentation site](https://tyohdeveloper.github.io/multiCalc/): the published docs on GitHub Pages.
- [Requirements](docs/requirements/README.md): agreed requirements.
- [Wiki](docs/wiki/Home.md): concepts, decisions, and open questions, by topic.
- [Schemas](docs/schemas/README.md): draft JSON Schemas for data-defined calculators.

## Engineering standards

multiCalc will follow the shared
[engineering standards](https://github.com/tyohDeveloper/engineering-standards). They are not
finished, so multiCalc has **not adopted them yet**: this is a pointer only. No
version is pinned, and no adoption record or checks are in the repository. They
will be brought over at the appropriate time, in a later, separate change.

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
4. Make sure any change keeps the agreed requirements.
5. Record each item in one place only (see below).

### One place for everything

Each requirement, decision, direction, and open question is recorded in exactly
one place. Other places don't restate it. Where an item must be referred to
from another area (rarely), the reference is by name, never a hyperlink: for
example R13, #28, or "the Calculator selection wiki page". Hyperlinks are used
only for navigation (this README's Documentation list, the documentation index,
the wiki Home page, and page footers) and for external sources.

These rules, together with the priorities and dependencies on the Requirements
page, are proposed for the shared engineering standards (engineering-standards
issue #43). The standards
already apply similar rules to code. Until the standards adopt them, they are
local to multiCalc.

| Item | Its one place |
|---|---|
| Agreed requirements | Requirements page |
| Concepts, decisions, directions, and open questions | The topic's wiki page |
| A question's discussion and resolution | Its GitHub issue |
| Data structure | The schemas |
| Status, standards pointer, contributing, license | This README |
| Dated record of changes | CHANGELOG.md |

By contributing, you agree that your contributions are licensed under the
project's MIT License.

## License

multiCalc is released under the [MIT License](LICENSE).
