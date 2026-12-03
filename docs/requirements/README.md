# Requirements

multiCalc's agreed requirements. Requirements are discovered through the
process, not written up front. The first drafts were collected in
[issue #5](https://github.com/tyohDeveloper/multiCalc/issues/5), now closed. New requirements are proposed in their own
issues and are added here only after they are discussed and agreed on.

## Requirements

Agreed requirements. R1–R12 match the drafts in issue #5.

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
- **R13. Calculator selection (medium priority):** multiCalc offers multiple
  calculators, and the user can switch between them on the fly. See
  [Calculator selection](../wiki/Calculator-Selection.md).

## Decisions and open questions

Decisions, directions, and open questions are kept on the topic pages of the
[wiki](../wiki/Home.md), not here. When one is agreed as a requirement, it is
added above and removed from its wiki page.
