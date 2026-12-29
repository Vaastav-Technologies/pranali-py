# CLAUDE.md

Guidance for Claude Code and other coding agents working in this repository.

## What this is

Pranali gives local programs a REST-style interface (`get`, `patch`, `delete`) without a network or a TCP port. This repository is the Python library.

- **Project and package name:** `pranali`
- **Command-line program:** `lrq`, short for "local request"
- **Repository:** `Vaastav-Technologies/pranali-py`

`README.md` describes the intended behaviour. Read it before designing or changing anything.

## Current state

There is no code yet. Don't describe a feature as working, in docs or commit messages, until it exists and is tested. When you add the first code, also add the setup, test, lint and type-check commands to this file.

## Decisions already made

Keep to these unless a maintainer changes them.

- Apps speak plain HTTP over a Unix domain socket, or a named pipe on Windows. Never open a TCP port by default.
- Routes are declared with decorators in the style of Flask and FastAPI: `@app.get("/orders/{id}")`.
- The first path segment names the app or adapter. The rest is matched against its routes.
- Data goes to `stdout`. Errors and diagnostics go to `stderr`. Never mix them, because output is meant to be piped.
- Tables (lists of flat records) default to TSV. Single records and nested data default to JSON. `--format` overrides this.
- TSV values escape backslash as `\\`, tab as `\t` and new line as `\n`. Escaping must be reversible.
- Exit codes: `0` for success, `4` for a bad request (HTTP 4xx), `5` for an app failure (HTTP 5xx).
- `--batch` keeps `lrq` running. It reads one request per line and answers in order, with a status line and headers for each answer, and chunked encoding when the length isn't known.
- Only the user who started an app can call it by default. Don't loosen socket permissions without an explicit option.

## Open questions

Don't settle these silently in code. Ask a maintainer, then update this file and the README.

- Does `pip install pranali` include `lrq`? One proposal is a Python version first, replaced later by a single Rust binary shared by every language.
- How does batch mode carry a request body, for example for `patch`?
- Is there a verb for creating records, such as `post`?
- Does TSV output have a header row, or an option for one?
- How does a user tell the SQLite and files adapters which database or folder to use?
- How does `lrq` find running apps, and what happens if two use the same name?
- Which exit code does `lrq` use for its own failures, such as an app that isn't running?

## Conventions

These match the other Vaastav Technologies Python projects, such as `py-gitbolt` and `py-logician`.

- Python 3.12 or newer.
- `src/` layout, with the package in `src/pranali`, configured in `pyproject.toml`.
- Full type annotations, checked with `mypy`. Lint with `ruff`.
- Tests run with `pytest`, including doctests in docstrings.
- Licensed under Apache 2.0. Check that any new dependency is compatible, and prefer the standard library.

## Working here

- Test through real pipes and sockets as well as unit tests, because that is how people will use this.
- Cover values that contain tabs, new lines, backslashes and non-ASCII text.
- Keep the README in step with behaviour: change both in the same commit.
- This repository is public. Never commit credentials, private paths or details of unreleased company projects.
