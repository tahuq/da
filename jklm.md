# nawit

nawit checks URLs for emptyseg ranking problems and prints a short, stable report you can diff in CI.

nawit - emptyseg ranking for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Running it

```sh
python -m nawit sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: the WHATWG URL standard and RFC 3986 parse some inputs differently. Also, query parameter order is not significant to most servers but breaks naive caching.

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Internationalized domain names are compared in punycode form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N URLs |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
nawit [note] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
nawit [pass] URL #2: query parameter order is not significant to most servers but
nawit [pass] URL #3: default ports (80, 443) are usually dropped in canonical for
nawit [pass] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
nawit [pass] URL #5: internationalized domain names are compared in punycode form
nawit [repair] URL #6: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
