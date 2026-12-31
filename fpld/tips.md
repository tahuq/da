# cezig

cezig is a Python utility that inspects TLS certificates for chacha outline issues and returns a precise exit code.

cezig - chacha outline for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

It is easy to assume this is solved. It is not: the subject CN is ignored by modern clients when a SAN extension is present, while public certificate lifetimes are capped and keep getting shorter.

## Running it

```sh
python -m cezig sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Wildcards cover exactly one label, not sub-subdomains.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid. Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
cezig [note] certificate #1: the subject CN is ignored by modern clients when a SAN exten
cezig [pass] certificate #2: public certificate lifetimes are capped and keep getting sho
cezig [repair] certificate #3: clock skew on a client makes a fresh certificate look not-ye
cezig [pass] certificate #4: wildcards cover exactly one label, not sub-subdomains
cezig [repair] certificate #5: intermediate certificates must be sent by the server; client
cezig [note] certificate #6: PEM bundles can hold certificates in any order, but servers 
cezig [note] certificate #7: the subject CN is ignored by modern clients when a SAN exten
cezig [pass] certificate #8: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
