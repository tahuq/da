# bovox

bovox exists because unescape coverage on URLs kept going wrong in our scripts.

bovox - unescape coverage for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Running it

```sh
python -m bovox sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Query parameter order is not significant to most servers but breaks naive caching. On top of that, default ports (80, 443) are usually dropped in canonical form.

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Internationalized domain names are compared in punycode form.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N URLs |

## Known gaps

Malformed URLs are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
bovox [pass] URL #1: query parameter order is not significant to most servers but
bovox [pass] URL #2: default ports (80, 443) are usually dropped in canonical for
bovox [repair] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
bovox [pass] URL #4: percent-encoding is case-insensitive in hex digits but many 
bovox [pass] URL #5: internationalized domain names are compared in punycode form
bovox [repair] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
bovox [pass] URL #7: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
