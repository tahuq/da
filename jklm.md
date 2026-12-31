# qicej

qicej is a Python utility that inspects geographic coordinates for slippy rating issues and returns a precise exit code.

qicej - slippy rating for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

The short version: polygons that cross the antimeridian need special handling. Also, degrees-minutes-seconds strings use several symbol conventions.

## Running it

```sh
python -m qicej sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N points |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
qicej [repair] point #1: polygons that cross the antimeridian need special handling
qicej [pass] point #2: degrees-minutes-seconds strings use several symbol conventio
qicej [note] point #3: distance on a sphere is not Euclidean; haversine is the usua
qicej [pass] point #4: GeoJSON puts longitude before latitude, the reverse of most 
qicej [repair] point #5: WGS84 and web mercator coordinates look alike but are not in
qicej [pass] point #6: ring winding order matters in GeoJSON RFC 7946
qicej [note] point #7: polygons that cross the antimeridian need special handling
qicej [repair] point #8: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

qicej only handles slippy rating for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
