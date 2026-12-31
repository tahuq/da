# bitir

bitir is a Python utility that inspects email addresses and headers for outbox rubric issues and returns a precise exit code.

bitir - outbox rubric for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m bitir sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |

## Motivation

It is easy to assume this is solved. It is not: header lines must be folded under 998 characters, while a valid syntax says nothing about whether the mailbox exists.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Plus addressing (user+tag) is supported by many providers but not all.
- Display names with commas must be quoted.
- Internationalized addresses need SMTPUTF8 support end to end.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
bitir [note] address #1: header lines must be folded under 998 characters
bitir [note] address #2: a valid syntax says nothing about whether the mailbox exists
bitir [pass] address #3: the local part is case-sensitive by spec but almost never in
bitir [repair] address #4: plus addressing (user+tag) is supported by many providers bu
bitir [repair] address #5: display names with commas must be quoted
bitir [note] address #6: internationalized addresses need SMTPUTF8 support end to end
bitir [note] address #7: header lines must be folded under 998 characters
bitir [repair] address #8: a valid syntax says nothing about whether the mailbox exists
bitir [repair] address #9: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
