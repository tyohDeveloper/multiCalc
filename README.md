# multiCalc

Tools for rapidly creating web calculators.

> Status: pre-development. This repository currently holds concepts,
> requirements, and documentation only. No code or architecture has been
> committed yet; both will follow the shared engineering standards once those
> are ready.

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
