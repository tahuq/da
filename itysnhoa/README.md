# sosic

sosic checks color values for opacity hotspot problems and prints a short, stable report you can diff in CI.

sosic - opacity hotspot for color values, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

The short version: HSL lightness is not perceptually uniform; OKLCH is closer. Also, hex colors come in 3, 4, 6 and 8 digit forms.

## Running it

```sh
python -m sosic sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- Alpha may be written as 0-1 or as a percentage.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- WCAG contrast uses relative luminance, not perceived lightness.

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
sosic [note] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
sosic [pass] color #2: hex colors come in 3, 4, 6 and 8 digit forms
sosic [note] color #3: named CSS colors differ slightly from X11 names with the sam
sosic [note] color #4: alpha may be written as 0-1 or as a percentage
sosic [repair] color #5: sRGB values are gamma-encoded, so averaging them darkens the
sosic [note] color #6: WCAG contrast uses relative luminance, not perceived lightne
sosic [repair] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
sosic [note] color #8: hex colors come in 3, 4, 6 and 8 digit forms
sosic [note] color #9: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

sosic only handles opacity hotspot for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
