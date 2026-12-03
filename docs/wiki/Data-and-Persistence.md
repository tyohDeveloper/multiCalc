# Data and persistence

## Principles

- **No backend.** Nothing is stored on a server.
- **Local to the user.** Any datastore a calculator needs stays on the user's
  device, so no authentication or authorization is needed.
- **Download/upload.** The preferred way to persist data is saving to and
  loading from the user's own file system.
- **Tolerant of bad data.** Malformed or corrupt files are ignored, not fatal.
  A calculator keeps working and never throws because of data it can't read.

## Open questions

- What should a user be told, if anything, when a file is ignored? ([#27](https://github.com/tyohDeveloper/multiCalc/issues/27))
- Is browser storage acceptable as a convenience cache alongside
  download/upload? ([#28](https://github.com/tyohDeveloper/multiCalc/issues/28))

[Home](Home.md)
