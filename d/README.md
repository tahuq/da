# pides

pides is a Python utility that inspects URLs for semicolon measure issues and returns a precise exit code.

pides - semicolon measure for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

The short version: query parameter order is not significant to most servers but breaks naive caching. Also, the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Running it

```sh
python -m pides sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized domain names are compared in punycode form.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Default ports (80, 443) are usually dropped in canonical form.

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
pides [pass] URL #1: query parameter order is not significant to most servers but
pides [note] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
pides [note] URL #3: internationalized domain names are compared in punycode form
pides [pass] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
pides [repair] URL #5: default ports (80, 443) are usually dropped in canonical for
pides [note] URL #6: percent-encoding is case-insensitive in hex digits but many 
pides [repair] URL #7: query parameter order is not significant to most servers but
pides [note] URL #8: the WHATWG URL standard and RFC 3986 parse some inputs diffe
pides [note] URL #9: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

pides only handles semicolon measure for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
