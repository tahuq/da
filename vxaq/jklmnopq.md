# xunaw

xunaw checks version strings for compare sweep problems and prints a short, stable report you can diff in CI.

xunaw - compare sweep for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Getting it

```sh
npm install github:tahuq/da
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xunaw sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

It is easy to assume this is solved. It is not: a leading v is common in tags but not part of the semver grammar, while numeric pre-release identifiers compare numerically, others lexically.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Pre-release versions sort before the release with the same core version.
- Build metadata after + is ignored for precedence.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid.

## Sample output

```
xunaw [repair] version #1: a leading v is common in tags but not part of the semver gra
xunaw [pass] version #2: numeric pre-release identifiers compare numerically, others 
xunaw [pass] version #3: caret ranges treat 0.x versions differently from 1.x and abo
xunaw [note] version #4: pre-release versions sort before the release with the same c
xunaw [repair] version #5: build metadata after + is ignored for precedence
xunaw [pass] version #6: leading zeros in numeric fields are invalid
xunaw [note] version #7: a leading v is common in tags but not part of the semver gra
xunaw [note] version #8: numeric pre-release identifiers compare numerically, others 
xunaw [repair] version #9: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

xunaw only handles compare sweep for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
