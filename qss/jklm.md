# zinop

zinop exists because keyid rubric on TLS certificates kept going wrong in our scripts.

zinop - keyid rubric for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

Background. Intermediate certificates must be sent by the server; clients rarely fetch them. On top of that, the subject CN is ignored by modern clients when a SAN extension is present.

## Running it

```sh
python -m zinop sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- Public certificate lifetimes are capped and keep getting shorter.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
zinop [note] certificate #1: intermediate certificates must be sent by the server; client
zinop [note] certificate #2: the subject CN is ignored by modern clients when a SAN exten
zinop [repair] certificate #3: wildcards cover exactly one label, not sub-subdomains
zinop [pass] certificate #4: public certificate lifetimes are capped and keep getting sho
zinop [note] certificate #5: PEM bundles can hold certificates in any order, but servers 
zinop [repair] certificate #6: clock skew on a client makes a fresh certificate look not-ye
zinop [repair] certificate #7: intermediate certificates must be sent by the server; client
zinop [repair] certificate #8: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

zinop only handles keyid rubric for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
