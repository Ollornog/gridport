---
id: ADR-1
type: Decision
title: Standard library only, every file an attack, write values and never edit
status: erledigt
created: 2026-12-29
---

## Context

gridport began as the spreadsheet reader of UnderDoc, a server that shows files people upload. Such a reader runs on
whatever a stranger sends, and a library that pulls in a large dependency (excelize reads a whole file into memory and
renders only part of the number formats) hands its risks to every program that uses it.

## Decision

- **Nothing but the Go standard library**, held by `TestOnlyTheStandardLibrary`.
- **Every file is an attack:** reading stops at limits of size, count and time and says why (`LimitError`,
  `ErrBomb`); a zip directory is counted before Go's zip reader reads it; a document type declaration is refused;
  macros are never opened; a panic of the reader becomes `ErrUnreadable`.
- **Hidden stays hidden** in every grid, CSV and written file; hiding is no protection, and the README says so.
- **Write new files of values, never edit:** `WriteXLSX`, `WriteODS` and `WriteCSV` write values and number formats;
  a text is never a formula. Editing an existing file is left to the programs made for it.
- **Number formats are held against LibreOffice** (`testdata/libreoffice`), and where gridport differs it keeps to
  Excel and names the difference.

## Consequences

- Features that need more than values (charts, styles, formulas computed) are out of scope.
- The LibreOffice oracle is made by hand (`tools/libreoffice/run.sh`), not in the CI; the CI holds the checked-in
  result.
