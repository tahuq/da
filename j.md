# dirud

dirud exists because maildir assay on email addresses and headers kept going wrong in our scripts.

dirud - maildir assay for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

Background. The local part is case-sensitive by spec but almost never in practice. On top of that, display names with commas must be quoted.

## Running it

```sh
python -m dirud sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Header lines must be folded under 998 characters.
- Internationalized addresses need SMTPUTF8 support end to end.
- Plus addressing (user+tag) is supported by many providers but not all.
- A valid syntax says nothing about whether the mailbox exists.

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
dirud [pass] address #1: the local part is case-sensitive by spec but almost never in
dirud [pass] address #2: display names with commas must be quoted
dirud [repair] address #3: header lines must be folded under 998 characters
dirud [pass] address #4: internationalized addresses need SMTPUTF8 support end to end
dirud [repair] address #5: plus addressing (user+tag) is supported by many providers bu
dirud [repair] address #6: a valid syntax says nothing about whether the mailbox exists
dirud [pass] address #7: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

dirud only handles maildir assay for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

dirud only handles maildir assay for email addresses and headers. Anything else is left to other tools.
