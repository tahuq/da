# cafow

cafow exists because geojson catalog on geographic coordinates kept going wrong in our scripts.

cafow - geojson catalog for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

Background. Degrees-minutes-seconds strings use several symbol conventions. On top of that, GeoJSON puts longitude before latitude, the reverse of most maps.

## Running it

```sh
python -m cafow sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Polygons that cross the antimeridian need special handling.
- Ring winding order matters in GeoJSON RFC 7946.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable. Polygons that cross the antimeridian need special handling. Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
cafow [note] point #1: degrees-minutes-seconds strings use several symbol conventio
cafow [note] point #2: GeoJSON puts longitude before latitude, the reverse of most 
cafow [pass] point #3: WGS84 and web mercator coordinates look alike but are not in
cafow [repair] point #4: polygons that cross the antimeridian need special handling
cafow [repair] point #5: ring winding order matters in GeoJSON RFC 7946
cafow [repair] point #6: distance on a sphere is not Euclidean; haversine is the usua
cafow [repair] point #7: degrees-minutes-seconds strings use several symbol conventio
cafow [pass] point #8: GeoJSON puts longitude before latitude, the reverse of most 
cafow [repair] point #9: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
