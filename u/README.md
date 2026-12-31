# vanov

vanov checks TLS certificates for keyusage catalog problems and prints a short, stable report you can diff in CI.

vanov - keyusage catalog for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m vanov sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: intermediate certificates must be sent by the server; clients rarely fetch them. Also, PEM bundles can hold certificates in any order, but servers expect leaf first.

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- Wildcards cover exactly one label, not sub-subdomains.
- The subject CN is ignored by modern clients when a SAN extension is present.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
vanov [pass] certificate #1: intermediate certificates must be sent by the server; client
vanov [repair] certificate #2: PEM bundles can hold certificates in any order, but servers 
vanov [repair] certificate #3: public certificate lifetimes are capped and keep getting sho
vanov [repair] certificate #4: wildcards cover exactly one label, not sub-subdomains
vanov [note] certificate #5: the subject CN is ignored by modern clients when a SAN exten
vanov [note] certificate #6: clock skew on a client makes a fresh certificate look not-ye
vanov [note] certificate #7: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
