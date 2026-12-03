# Requirements

multiCalc's agreed requirements. Requirements are discovered through the
process, not written up front. The first drafts were collected in
issue #5, now closed. New requirements are proposed in their own
issues and are added here only after they are discussed and agreed on.

## Requirements

Agreed requirements. R1–R12 match the drafts in issue #5. Numbers are stable
and never reused, so they don't show the hierarchy. Top-level requirements are
R1 and R14–R17; every other requirement names its one parent, and a parent
doesn't list its children.

- **R1. Rapid creation (must):** it is fast to create new web calculators from a
  description or definition, instead of building each one from scratch.
- **R2. Single standalone file (parent R14):** the primary deliverable is a single,
  standalone HTML5 file that runs in a modern browser with no server, install,
  or network connection.
- **R3. Native wrapping (parent R14):** a calculator can be wrapped as a native app for
  iOS, macOS, Windows, and Android, and possibly Linux.
- **R4. Many devices (parent R14):** where possible, a calculator runs on desktop browsers,
  tablets and phones of different sizes, and in the wrapped apps.
- **R5. No backend (parent R15):** nothing is stored on a server.
- **R6. Local data (parent R15):** any datastore is local to the user, so no authentication
  or authorization is needed.
- **R7. Download/upload persistence (parent R15):** persistent data is saved and loaded by
  download/upload to and from the user's file system.
- **R8. Tolerance of bad data (parent R15):** malformed or corrupt local files are ignored,
  not treated as fatal. The calculator keeps working and doesn't throw.
- **R9. Basic by default (parent R16):** most calculators need only basic input,
  computation, and display.
- **R10. Advanced features only where they earn their place (parent R16):** memory,
  programming, file I/O, and graphing are possible for advanced calculators
  only. Whether each is included depends on the scope questions
  (#63): user effort
  against quality of result, and whether another tool does it better.
- **R11. Device-modeled calculators (parent R17):** over time, calculators modeled on the
  HP Prime G2, TI-Nspire CX II CAS, HP 42 series, and HP 12 series. How
  faithful each is (#6), and which of their features are included
  (#68), depend on the emulation and scope questions.
- **R12. More devices (parent R17):** other major manufacturers and models may be added.
- **R13. Calculator selection (parent R17, medium priority):** multiCalc offers multiple
  calculators, and the user can switch between them on the fly. See
  Calculator selection.
- **R14. Runs anywhere from one artifact:** a calculator is built once and
  runs wherever its users are.
- **R15. Data stays with the user:** a calculator's data belongs to the user.
- **R16. Capability proportionate to need:** each calculator does what its
  users need, and no more.
- **R17. A range of calculators:** multiCalc offers more than one calculator.

## Priorities

Each requirement and decision task has a priority in two layers:

1. **What it supports:** the datatype or feature it belongs to, in the order
   set on the Numbers and display
   wiki page (real, then complex, and so on). Work for an earlier datatype
   comes before work for a later one.
2. **Level,** within that layer:

| Level | Label |
|---|---|
| Must | `priority: must` |
| High | `priority: high` |
| Medium | `priority: medium` |
| Nice to have | `priority: nice to have` |
| Low | `priority: low` |
| Very low | `priority: very low` |
| Almost certainly never | `priority: almost never` |
| Unspecified | `priority: unspecified` |

An item's level is recorded once: as its issue's label, or, for an agreed
requirement, beside it above.

**Unspecified** is a valid level. An unspecified item may be brought up for
decision earlier, because setting its priority is itself a decision.

**Asking a decision question:** the choices offered always include changing the
item's priority (to any level, including deferring it), as well as the answer
options. Choosing a new priority is a complete response; the answer can wait.

## Dependencies

Decisions should form a directed acyclic graph (DAG) where possible: a
decision depends only on decisions that can be made before it, so they can be
worked through in order. A cycle isn't forbidden, but it should be noticed and
broken where it can be. Dependencies are recorded once, as GitHub's "blocked
by" relationships between issues, not in the text.

## Decisions and open questions

Decisions, directions, and open questions are kept on the topic pages of the
wiki, not here. When one is agreed as a requirement, it is
added above and removed from its wiki page.
