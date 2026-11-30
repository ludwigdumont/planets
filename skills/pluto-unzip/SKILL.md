---
name: pluto-unzip
description: Unzip a crow-code packet (e.g. pluto/pluto.crow) into a given agent persona's dialect without losing facts.
---

# pluto-unzip

## Crow code v0 in one minute
- Line 1: `🐦‍⬛v<version>|<SUBJECT>`
- Then `key=value` pairs separated by `|`.
- `.` joins words, `!` negates (`dwarf!planet` = dwarf, not planet), `@` = authority/date,
  `:` = detail of the left side, `♥` / `♆` etc. are glyph keys (heart, Neptune).

## Steps
1. Parse every `key=value` into a fact list.
2. Load the persona file from `agents/<seat>.md`, read its Dialect section.
3. Write the unzip in that dialect. Every fact from step 1 must survive.
4. Self-check: list the facts you used; if one is missing, rewrite.

## Example
`moon=Charon|bary=out` →
- sisyphus: "Binary: Charon. Barycenter outside primary."
- jester: "Pluto and Charon waltz around a point in empty space."
- critic: "Barycenter outside Pluto ✓ (~2,100 km from its centre)."
