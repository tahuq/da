# rahic

rahic checks TOML files for comma metrics problems and prints a short, stable report you can diff in CI.

rahic - comma metrics for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

The short version: a table cannot be defined twice, even with the same keys. Also, integers are 64-bit, so larger values must be strings.

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m rahic sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Dotted keys and table headers can define the same table in conflicting ways.
- Inline tables cannot span multiple lines in TOML 1.0.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
rahic [note] table #1: a table cannot be defined twice, even with the same keys
rahic [repair] table #2: integers are 64-bit, so larger values must be strings
rahic [pass] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
rahic [repair] table #4: dotted keys and table headers can define the same table in c
rahic [repair] table #5: inline tables cannot span multiple lines in TOML 1.0
rahic [note] table #6: local date-times carry no offset and are easy to misread as 
rahic [repair] table #7: a table cannot be defined twice, even with the same keys
rahic [pass] table #8: integers are 64-bit, so larger values must be strings
rahic [pass] table #9: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
