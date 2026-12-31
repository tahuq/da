# difok

I wrote difok after the third time utc tally in TOML files broke a release; it is one Python file.

difok - utc tally for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m difok sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Motivation

The short version: local date-times carry no offset and are easy to misread as UTC. Also, inline tables cannot span multiple lines in TOML 1.0.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- A table cannot be defined twice, even with the same keys.
- Dotted keys and table headers can define the same table in conflicting ways.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings.

## Sample output

```
difok [pass] table #1: local date-times carry no offset and are easy to misread as 
difok [pass] table #2: inline tables cannot span multiple lines in TOML 1.0
difok [note] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
difok [repair] table #4: a table cannot be defined twice, even with the same keys
difok [repair] table #5: dotted keys and table headers can define the same table in c
difok [note] table #6: integers are 64-bit, so larger values must be strings
difok [pass] table #7: local date-times carry no offset and are easy to misread as 
difok [repair] table #8: inline tables cannot span multiple lines in TOML 1.0
difok [repair] table #9: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
