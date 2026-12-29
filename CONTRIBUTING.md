# Contributing

<b>English</b> · <a href="i18n/CONTRIBUTING.de.md">Deutsch</a>
<br /><br />

Thanks for taking the time. This is a small project, so the rules are short.

## Before you write code

**Open an issue first** for anything beyond a typo or an obvious bug. The reasoning behind the design lives in
[`backlog/`](backlog/) as decision records, so please read the relevant one before proposing to change it.

## Workflow

- Work on a **feature branch**, not on `main`.
- Run the checks before you push: `scripts/check.sh` (needs Go and Python 3). The full suite runs again in the pull request.
- gridport uses nothing but the Go standard library (`TestOnlyTheStandardLibrary`); a change that needs a dependency
  needs an issue first.
- Documentation and `CHANGELOG.md` travel in the **same commit** as the change they describe.
- Code, comments, commits and docs are in English. German exists as a translation only.
- Test files are made for the test or by LibreOffice from invented data (`testdata/`), never taken from real people.

## What the suite checks

Besides the Go tests, the suite enforces repository hygiene: required files, pinned GitHub Actions, workflow
permissions, changelog structure, and that the German and English documents keep the same shape. If hygiene fails,
fix the cause instead of working around the check.

## Security-relevant changes

Anything touching a limit, hidden content, defusing or the XML gridport writes needs a test that would have caught
the problem it fixes. If you found a vulnerability, please follow [SECURITY.md](SECURITY.md) instead of opening a pull
request.

## Code of Conduct

By participating you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).

<br /><br />
<p align="right"><img src="docs/gridport.png" alt="gridport" width="60" height="60"></p>
