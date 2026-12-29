<p align="center"><img src="docs/gridport.png" width="250" height="250" alt="gridport logo"></p>
<h1 align="center">gridport</h1>

<p align="center"><b>English</b> · <a href="i18n/README.de.md">Deutsch</a></p>

<p align="right"><a href="https://github.com/Ollornog/gridport/actions/workflows/ci.yml"><img src="https://github.com/Ollornog/gridport/actions/workflows/ci.yml/badge.svg" alt="ci"></a></p>

gridport reads spreadsheets into tables, in Go, with nothing but the standard library: SpreadsheetML (`.xlsx`, `.xlsm`),
OpenDocument (`.ods`), and CSV or TSV. It is written for servers that read files people upload, so every file is
treated as an attack: the reader stops at limits of size, count and time and says why, instead of running out of
memory.

- **Read only, as saved.** Cells hold the values their program stored; no formula is computed (a formula saved without
  its result is a cell of kind `Uncomputed`). OpenDocument keeps the text its program displayed beside each value, and
  gridport keeps that text.
- **Number formats rendered.** The format codes of SpreadsheetML (ECMA-376, Part 1, 18.8.30 and 18.8.31) are rendered
  in a language (`English`, `German`, or `LangOf` an `Accept-Language` header), held against what LibreOffice
  displays (`testdata/libreoffice`).
- **Hidden stays hidden.** Hidden sheets keep their name and never their cells; hidden rows and columns are listed and
  left out of every grid and CSV. Hiding is no protection: whoever has the file can read it.
- **Macros are never opened**, and a file that declares an XML document type is refused.
- **A grid to show and a CSV to hand out.** `Workbook.Grid` lays a rectangle out as it shows (visible rows and
  columns, merged cells spanning, pages of rows); `WriteCSV` writes a rectangle as CSV with every field quoted and
  every text that a spreadsheet program would take for a formula defused (`Defuse`).

- **Writes new files of values.** `WriteXLSX` and `WriteODS` write new `.xlsx` and `.ods` files that LibreOffice opens
  with their numbers as numbers (below); a text is never a formula.

Status: version 0. The API may still change before 1.0; [UnderDoc](https://github.com/Ollornog/UnderDoc) uses it.

## Use

```sh
go get github.com/Ollornog/gridport@latest
```

```go
f, _ := os.Open("budget.xlsx")
info, _ := f.Stat()
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()
wb, err := gridport.Read(ctx, f, info.Size(), gridport.TypeXLSX, "budget.xlsx")
var limit *gridport.LimitError
switch {
case errors.As(err, &limit), errors.Is(err, gridport.ErrBomb):
	// too large: limit.Error() is a sentence for a person
case err != nil:
	// gridport.ErrUnreadable: no spreadsheet gridport knows, or a broken one
}
s, visible := wb.Sheet("Budget")
if visible {
	grid := wb.Grid(s, s.Used(), gridport.German, 0, 500) // the first 500 visible rows, in German
	_ = grid
	_ = gridport.WriteCSV(os.Stdout, wb, s, s.Used())
}
```

The API in short (`go doc github.com/Ollornog/gridport`):

| What | Names |
|---|---|
| Read | `Read`, `Readable`, `TypeXLSX`, `TypeXLSM`, `TypeODS`, `TypeCSV`, `TypeTSV`, `CSVSheetName` |
| Model | `Workbook` (`Sheets`, `Names`, `Tables`, `Formats`, `Date1904`, `App`), `Sheet`, `Row`, `Cell` and its kinds, `Name`, `Table`, `Rect` |
| Show | `Workbook.Display`, `Workbook.Format`, `Workbook.Grid`, `Sheet.Used`, `Sheet.ShownRows`, `Sheet.RowHidden`, `Sheet.ColHidden` |
| Formats | `Lang`, `English`, `German`, `LangOf`, `BuiltInCode`, `FormatNumber`, `FormatText` |
| Addresses | `ColName`, `CellName`, `ParseCell`, `ParseRect`, `SplitRef` |
| Write | `WriteCSV`, `Defuse`, `WriteXLSX`, `WriteODS`, `FromRows`, `Workbook.Extract` |
| Limits | the constants `Max…`, `LimitError`, `ErrBomb`, `ErrUnreadable`, `ZipParts`, `Workbook.MemoryEstimate` |

The JSON form of a `Workbook` is part of the API: a program may keep what was read and load it again without reading
the file. Its field names stay within a major version.

## Limits

A workbook may have at most 256 sheets, a million cells with content, a million shared strings, 100,000 merged areas,
10,000 names and tables, 65,536 styles and 1,000 custom formats, 100 MiB of text in its cells (a text counted as often
as it stands, so a shared string in a million cells counts a million times), and twice Excel's rows of hidden rows and
columns. A package may have at most 2,000 parts, none more than 200 times larger unpacked than packed, and 100 MiB
unpacked in all; its directory is counted before Go's zip reader reads it (`ZipParts`). A cell holds at most 32,767
characters, a format code 255. A page of a grid holds at most 256 columns and 8 MiB of text; a CSV covers at most a
million cells. Reading stops when its context ends; give it a deadline. A panic of the reader becomes `ErrUnreadable`.

The tests hold each limit against a file made to break it: zip bombs, too many parts, a directory that lies about its
count, entities, a shared string in every cell, a format of 255 `@`, a merge as large as the sheet, a lone cell at
`XFD1048576`, every row hidden, a column hidden 500 times (`defence_test.go`, `attack_test.go`, `leftovers_test.go`,
`zip_test.go`).

## Fixtures

`testdata/libreoffice` holds a workbook made by LibreOffice (number formats, dates, formulas with their results, an
error, merged cells, a hidden row, column and sheet, names and a database range) as `.xlsx`, `.ods` and `.csv`, and what
LibreOffice displays in each cell, in English and German. `tools/libreoffice/run.sh fixtures` makes them with
`tools/libreoffice/make.py` in a container with LibreOffice and `python3-uno` (`tools/libreoffice/Dockerfile`);
`VERSION` names the LibreOffice that did.

`testdata/libreoffice/written` holds the files gridport writes of the fixture's visible cells and of some fifty number
formats (`accept_test.go`), as `.xlsx` and as `.ods` in English and German, and what LibreOffice shows when it opens
them: the text of each cell, whether it holds a value or a text, and the value. `tools/libreoffice/run.sh accept` writes
the files again and has LibreOffice open them; run it when the writer changes, since `TestWrittenFilesAcceptedByLibreOffice`
fails when the files gridport writes are no longer the accepted ones. The test lists where LibreOffice shows a cell
otherwise than gridport and why (`knownDifference`): a figure space for `?`, the serial numbers before 1 March 1900,
seconds cut off instead of rounded, a half of a denominator rounded to even, and the German forms of LibreOffice for
`/` in dates, `AM/PM` and `%`; gridport keeps to Excel there.

## Writing

gridport writes new files of values, for data that leaves a program; editing existing files is not a goal.

- `WriteXLSX` writes the visible sheets of a workbook as SpreadsheetML: texts as inline strings, numbers with their
  number format, booleans; an error or a text OpenDocument displayed as its text, a formula without its result as
  nothing. Sheet names are mended to what Excel takes (31 characters, none of `[]:*?/\`, each once).
- `WriteODS` writes them as OpenDocument: texts with their spaces, tabs and lines kept, booleans, and numbers as
  numbers with the number style of their format in the language given (ODF 1.3, 16.29: numbers, percentages,
  scientific numbers, fractions, dates and times, with the sections of a format joined as LibreOffice joins them), the
  text they show beside. What OpenDocument cannot hold as gridport shows it is written as the text it shows: a format
  with a condition (`[<100]`), `?` among the digits, literals between them (`000-000`), `General` among literals, a
  fraction without a whole part, `mmmmm`, `a/p`, `AM/PM` with a fraction of a second in another language than English,
  and a date before 1 March 1900, which the system of 1900 counts with its 29 February.
- A text is always written as text: a text that starts with `=` never becomes a formula in XLSX or ODS. Only CSV needs
  `Defuse`, which `WriteCSV` applies.
- `Workbook.Extract` takes the visible cells of a rectangle as a new workbook, as `WriteCSV` writes them (hidden rows
  and columns out, the rest together from A1, no merges, names or tables); `FromRows` makes a workbook of rows of text,
  a text that is a plain number becoming a number. Both keep to the limits of reading.

The written files are read back by the tests and show every cell of the LibreOffice fixture as LibreOffice showed it
(`write_test.go`), and LibreOffice opens them as numbers with their values and shows them as gridport does (Fixtures,
above).

## Development

`scripts/check.sh` runs what the CI runs: the hygiene of the repository, gofmt, `go mod tidy`, `go vet`, staticcheck,
govulncheck and the tests with the race detector, then the residue check. LibreOffice is not part of it; the fixtures
and the acceptance are checked in and made anew by hand (Fixtures, above). See [CONTRIBUTING.md](CONTRIBUTING.md); the
decisions are in [`backlog/`](backlog/).

gridport began as the spreadsheet reader of UnderDoc and moved out of it with its history on 2026-12-29 (maintainer
decision); its module path was `github.com/Ollornog/gridport` from the start, so no import changed.

## Licence

MIT, see [LICENSE](LICENSE). gridport uses nothing but the Go standard library (BSD-3-Clause, the licence of Go itself),
which every Go program carries; it adds no third-party code and no notice beyond its own.
