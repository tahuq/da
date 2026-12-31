# waguq

I wrote waguq after the third time values rating in TOML files broke a release; it is one Python file.

waguq - values rating for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

It is easy to assume this is solved. It is not: arrays of tables ([[x]]) and plain arrays look similar but behave differently, while local date-times carry no offset and are easy to misread as UTC.

## Running it

```sh
python -m waguq sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Inline tables cannot span multiple lines in TOML 1.0.
- Integers are 64-bit, so larger values must be strings.
- Dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
waguq [note] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
waguq [repair] table #2: local date-times carry no offset and are easy to misread as 
waguq [note] table #3: a table cannot be defined twice, even with the same keys
waguq [pass] table #4: inline tables cannot span multiple lines in TOML 1.0
waguq [pass] table #5: integers are 64-bit, so larger values must be strings
waguq [note] table #6: dotted keys and table headers can define the same table in c
waguq [pass] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
waguq [pass] table #8: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

waguq only handles values rating for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
