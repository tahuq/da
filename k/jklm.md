# honad

I wrote honad after the third time chacha tally in TLS certificates broke a release; it is one Python file.

honad - chacha tally for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

It is easy to assume this is solved. It is not: PEM bundles can hold certificates in any order, but servers expect leaf first, while clock skew on a client makes a fresh certificate look not-yet-valid.

## Running it

```sh
python -m honad sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- The subject CN is ignored by modern clients when a SAN extension is present.
- Public certificate lifetimes are capped and keep getting shorter.

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N certificates |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
honad [note] certificate #1: PEM bundles can hold certificates in any order, but servers 
honad [pass] certificate #2: clock skew on a client makes a fresh certificate look not-ye
honad [note] certificate #3: intermediate certificates must be sent by the server; client
honad [note] certificate #4: the subject CN is ignored by modern clients when a SAN exten
honad [repair] certificate #5: public certificate lifetimes are capped and keep getting sho
honad [repair] certificate #6: wildcards cover exactly one label, not sub-subdomains
honad [pass] certificate #7: PEM bundles can hold certificates in any order, but servers 
honad [note] certificate #8: clock skew on a client makes a fresh certificate look not-ye
honad [note] certificate #9: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
