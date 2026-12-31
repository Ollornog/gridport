---
id: T-1
type: Task
title: "Number formatter: `?` padding and fractions as Excel and LibreOffice show them"
status: erledigt
milestone: M-2
points: 2
created: 2026-12-29
---

## What

`?` in a format code stands for a digit or, where there is none, a space as wide as a digit. gridport writes nothing
there today; LibreOffice writes a figure space (U+2007), Excel a space. In fractions (`# ??/??`) this pads numerator and
denominator, so that the slashes of a column line up.

## Done when

- `FormatNumber` pads `?` as Excel does (or as LibreOffice does, decided and written down as an ADR), on both sides of
  the decimal point and in fractions.
- The rule "figure space for `?`" in `knownDifference` (`accept_test.go`) is gone or narrowed to what the decision keeps,
  and `TestWrittenFilesAcceptedByLibreOffice` is green after `tools/libreoffice/run.sh accept`.
- `WriteODS` writes the codes with `?` that it can now hold as number styles (`number:min-integer-digits` does not
  pad; check whether `loext` or a text style does) or keeps them as text, with the README list updated.

## Closed (2026-12-31)

Already true in the code: `FormatNumber` pads `?` with a space on both sides of the point and in fractions, as Excel does. The one remaining difference to LibreOffice (a figure space instead of a space) is the documented decision in the README and `knownDifference`; `WriteODS` writes `?` among the digits as the text it shows, also documented.
