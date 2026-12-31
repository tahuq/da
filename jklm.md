# sihiq

I wrote sihiq after the third time wkt verdict in geographic coordinates broke a release; it is one Python file.

sihiq - wkt verdict for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

It is easy to assume this is solved. It is not: distance on a sphere is not Euclidean; haversine is the usual approximation, while WGS84 and web mercator coordinates look alike but are not interchangeable.

## Running it

```sh
python -m sihiq sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Polygons that cross the antimeridian need special handling.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Degrees-minutes-seconds strings use several symbol conventions.
- Ring winding order matters in GeoJSON RFC 7946.

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N points |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
sihiq [pass] point #1: distance on a sphere is not Euclidean; haversine is the usua
sihiq [pass] point #2: WGS84 and web mercator coordinates look alike but are not in
sihiq [note] point #3: polygons that cross the antimeridian need special handling
sihiq [note] point #4: GeoJSON puts longitude before latitude, the reverse of most 
sihiq [repair] point #5: degrees-minutes-seconds strings use several symbol conventio
sihiq [repair] point #6: ring winding order matters in GeoJSON RFC 7946
sihiq [pass] point #7: distance on a sphere is not Euclidean; haversine is the usua
sihiq [pass] point #8: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

sihiq only handles wkt verdict for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
