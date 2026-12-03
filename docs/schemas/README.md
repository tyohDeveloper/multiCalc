# Schemas (draft)

JSON Schemas for multiCalc's data-defined calculators. They are drafts; names
and structure may change.

Schemas use [JSON Schema 2020-12](https://json-schema.org/draft/2020-12/schema). Each data file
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

[`examples/`](examples) holds sample files that validate against these
schemas. They are illustrations, not a calculator.

See [Calculator definition](../wiki/Calculator-Definition.md) for the concepts and decisions.
