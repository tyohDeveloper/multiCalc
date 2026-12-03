# Localization

Localization will be supported. Four areas are in scope:

- **Language:** interface text and display names.
- **Numeric:** decimal mark, digit grouping, and digit characters.
- **Date:** date order and format.
- **Time:** time-of-day format and related conventions.

There is a default set of localizations. No mechanism for adding or changing
localizations has been specified yet.

## Language

Languages are identified by tags such as `en`. Regional variants such as
`en-us` sit under their base language, and other languages are possible.

Function labels (short and long) are localized by function symbol; see
[Functions and execution](Functions-and-Execution.md).

## Numeric formats

Supported number formats include:

| Format | Example |
|---|---|
| US common | 1,234,567.89 |
| EU common | 1.234.567,89 or 1 234 567,89 |
| Indian common (lakh/crore grouping) | 12,34,567.89 |
| Others, such as Swiss | 1'234'567.89 |

## Prior work

OmniUnitConverter-Calculator has working examples of language and numeric
localization:

- [Per-language interface text files](https://github.com/tyohDeveloper/OmniUnitConverter-Calculator/blob/main/docs/tasks/localization-per-language-files.md),
  including `en` and `en-us`.
- [Number format definitions](https://github.com/tyohDeveloper/OmniUnitConverter-Calculator/blob/main/client/src/lib/formatting.ts), including
  South Asian (Indian), Swiss, East Asian, and locale-tied traditional formats
  ([traditional format notes](https://github.com/tyohDeveloper/OmniUnitConverter-Calculator/blob/main/docs/tasks/traditional-number-format.md)).

These are examples to learn from, not decisions for multiCalc.

## Open questions

- How are localizations added or changed? ([#18](https://github.com/tyohDeveloper/multiCalc/issues/18))
- Is the number format independent of the language? ([#19](https://github.com/tyohDeveloper/multiCalc/issues/19))
- Does number entry follow the number format, or only display? ([#20](https://github.com/tyohDeveloper/multiCalc/issues/20))
- How do device settings interact with the user's locale? ([#21](https://github.com/tyohDeveloper/multiCalc/issues/21))
- Which date and time features do calculators need? ([#22](https://github.com/tyohDeveloper/multiCalc/issues/22))

[Home](Home.md)
