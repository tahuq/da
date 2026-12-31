# semuk

semuk checks email addresses and headers for xmailer recap problems and prints a short, stable report you can diff in CI.

semuk - xmailer recap for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m semuk sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. A valid syntax says nothing about whether the mailbox exists. On top of that, internationalized addresses need SMTPUTF8 support end to end.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- The local part is case-sensitive by spec but almost never in practice.
- Header lines must be folded under 998 characters.
- Display names with commas must be quoted.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters. Display names with commas must be quoted.

## Sample output

```
semuk [pass] address #1: a valid syntax says nothing about whether the mailbox exists
semuk [pass] address #2: internationalized addresses need SMTPUTF8 support end to end
semuk [pass] address #3: plus addressing (user+tag) is supported by many providers bu
semuk [repair] address #4: the local part is case-sensitive by spec but almost never in
semuk [note] address #5: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

semuk only handles xmailer recap for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
