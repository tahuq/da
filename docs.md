# zunav

zunav checks URLs for localhost hotspot problems and prints a short, stable report you can diff in CI.

zunav - localhost hotspot for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zunav sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Default ports (80, 443) are usually dropped in canonical form. On top of that, query parameter order is not significant to most servers but breaks naive caching.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Internationalized domain names are compared in punycode form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
zunav [pass] URL #1: default ports (80, 443) are usually dropped in canonical for
zunav [repair] URL #2: query parameter order is not significant to most servers but
zunav [repair] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
zunav [pass] URL #4: internationalized domain names are compared in punycode form
zunav [repair] URL #5: percent-encoding is case-insensitive in hex digits but many 
zunav [note] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
zunav [repair] URL #7: default ports (80, 443) are usually dropped in canonical for
zunav [pass] URL #8: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
