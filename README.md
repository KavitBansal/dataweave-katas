# DataWeave Katas

Daily DataWeave 2.0 practice to keep my Mule 4 transformation skills sharp. Everyday I work through short exercises ("katas") on realistic order data and commit my scripts here.

## Progress

| Day | Focus | Scripts |
|-----|-------|---------|
| 3 | Selectors, nulls, strings, numbers, dates, type coercion, XML, CSV | [Core](day03.md) · [Dates](day03_DateTime.md) · [XML](day03_XMLPractice.md) · [CSV](day03_csvPractice.md) |

Day numbers follow my study plan, where DataWeave starts on Day 3.

## Skills practiced

- **Selectors:** multi-value, index and range, filter selectors `[?( )]`, descendants `..`
- **Nulls and conditions:** `default`, the `?` key check, `if/else`, `skipNullOn`
- **Dates and times:** format patterns, time zones with `>>`, periods like `|P5D|`, `daysBetween`, epoch conversion
- **Formats:** JSON to XML with namespaces, attributes and CDATA, XML to JSON, and CSV in both directions

Scripts are written in MuleSoft's [DataWeave Playground](https://developer.mulesoft.com/learn/dataweave/playground).