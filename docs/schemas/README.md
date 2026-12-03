# Schemas (draft)

JSON Schemas for multiCalc's data-defined calculators. They are drafts: the
project is in pre-development and the engineering standards are not adopted
yet, so names and structure may change.

Schemas use [JSON Schema 2020-12](https://json-schema.org/draft/2020-12/schema).
Which version to keep, and how schemas are versioned, is open
([#72](https://github.com/tyohDeveloper/multiCalc/issues/72)). Each data file
carries a `schemaVersion`.

| Schema | One file per | Holds |
|---|---|---|
| [common](common.schema.json) | — | Shared definitions: symbol, shift state, locale tag |
| [function](function.schema.json) | function | Symbol, description link, stack effect, domain, effects |
| [binding](binding.schema.json) | project (single file) | Symbol → name of the code that runs it |
| [locale](locale.schema.json) | locale | Function labels (short, medium, long) and interface text by semantic key; a variant names the base it cascades to |
| [key](key.schema.json) | key | Function key (functions per shift state, numeric character, soft-shift sets) or shift key |
| [row](row.schema.json) | row | Key symbols, spread evenly |
| [calculator](calculator.schema.json) | calculator | Entry style, rows, shift states and their persistence, stack depth |

Everything links by symbol, and every function and key has a unique symbol.
Files that don't match their schema are malformed and are ignored (R8).

[`examples/`](examples) holds sample files that validate against these
schemas. They are illustrations, not a calculator.

See [Calculator definition](../wiki/Calculator-Definition.md) for the concepts.
