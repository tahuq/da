# xolad

I wrote xolad after the third time homoglyph rollup in URLs broke a release; it is one Python file.

xolad - homoglyph rollup for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

Background. A path of /a/../b normalizes to /b, which some proxies skip. On top of that, internationalized domain names are compared in punycode form.

## Running it

```sh
python -m xolad sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Default ports (80, 443) are usually dropped in canonical form.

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
| `--limit N` | inspect at most N URLs |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
xolad [repair] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
xolad [pass] URL #2: internationalized domain names are compared in punycode form
xolad [pass] URL #3: query parameter order is not significant to most servers but
xolad [pass] URL #4: percent-encoding is case-insensitive in hex digits but many 
xolad [repair] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
xolad [repair] URL #6: default ports (80, 443) are usually dropped in canonical for
xolad [repair] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

xolad only handles homoglyph rollup for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
