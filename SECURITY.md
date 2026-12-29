# Security Policy

<b>English</b> · <a href="i18n/SECURITY.de.md">Deutsch</a>
<br /><br />

## Reporting a vulnerability

Please report security problems **privately**, not as a public issue.

- Preferred: GitHub's [private vulnerability reporting](https://github.com/Ollornog/gridport/security/advisories/new)
- Alternatively by e-mail: mail@ollornog.de

Please include what you did, what you expected and what happened instead, plus the version or commit you
tested. A file that shows the problem helps most; make it of invented data.

## What you can expect

- **An acknowledgement within 14 days.** This project is maintained by one person in their spare time.
- An assessment of the report and, if confirmed, a fix or a documented mitigation.
- Credit in the release notes, unless you prefer otherwise.

## Supported versions

While the project is below 1.0, only the latest release receives fixes.

## Scope

gridport reads files that people upload, so every file is treated as an attack. Reports about these are especially
welcome:

- A file that makes gridport use far more memory or time than its limits allow, or panic past its recovery.
- A file whose hidden sheets, rows or columns show in a grid, a CSV or a written file.
- A cell that a spreadsheet program takes for a formula in a CSV, XLSX or ODS gridport wrote.
- A format code or a text that breaks the XML of a written file or brings markup into it.

<br /><br />
<p align="right"><img src="docs/gridport.png" alt="gridport" width="60" height="60"></p>
