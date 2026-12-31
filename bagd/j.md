# vatet

vatet checks URLs for authority overview problems and prints a short, stable report you can diff in CI.

vatet - authority overview for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

The short version: a path of /a/../b normalizes to /b, which some proxies skip. Also, default ports (80, 443) are usually dropped in canonical form.

## Running it

```sh
python -m vatet sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching.

## Sample output

```
vatet [pass] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
vatet [note] URL #2: default ports (80, 443) are usually dropped in canonical for
vatet [note] URL #3: percent-encoding is case-insensitive in hex digits but many 
vatet [repair] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
vatet [repair] URL #5: internationalized domain names are compared in punycode form
vatet [pass] URL #6: query parameter order is not significant to most servers but
vatet [note] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
vatet [note] URL #8: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

vatet only handles authority overview for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
