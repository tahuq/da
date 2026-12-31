# mocet

I wrote mocet after the third time wss recap in URLs broke a release; it is one Python file.

mocet - wss recap for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

The short version: a path of /a/../b normalizes to /b, which some proxies skip. Also, percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m mocet sample.url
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
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Default ports (80, 443) are usually dropped in canonical form.
- Internationalized domain names are compared in punycode form.

## Questions

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching.

## Sample output

```
mocet [note] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
mocet [pass] URL #2: percent-encoding is case-insensitive in hex digits but many 
mocet [pass] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
mocet [note] URL #4: default ports (80, 443) are usually dropped in canonical for
mocet [repair] URL #5: internationalized domain names are compared in punycode form
mocet [repair] URL #6: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

mocet only handles wss recap for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
