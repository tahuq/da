# vugiw

vugiw is a Python utility that inspects geographic coordinates for azimuth overview issues and returns a precise exit code.

vugiw - azimuth overview for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

The short version: ring winding order matters in GeoJSON RFC 7946. Also, WGS84 and web mercator coordinates look alike but are not interchangeable.

## Running it

```sh
python -m vugiw sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Degrees-minutes-seconds strings use several symbol conventions.

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling.

## Sample output

```
vugiw [repair] point #1: ring winding order matters in GeoJSON RFC 7946
vugiw [repair] point #2: WGS84 and web mercator coordinates look alike but are not in
vugiw [repair] point #3: GeoJSON puts longitude before latitude, the reverse of most 
vugiw [repair] point #4: distance on a sphere is not Euclidean; haversine is the usua
vugiw [pass] point #5: degrees-minutes-seconds strings use several symbol conventio
vugiw [pass] point #6: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

vugiw only handles azimuth overview for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
