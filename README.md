# darex

darex checks version strings for numeric metrics problems and prints a short, stable report you can diff in CI.

darex - numeric metrics for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Running it

```sh
npx darex sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Numeric pre-release identifiers compare numerically, others lexically. On top of that, build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:tahuq/da
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Leading zeros in numeric fields are invalid.
- Pre-release versions sort before the release with the same core version.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
darex [note] version #1: numeric pre-release identifiers compare numerically, others 
darex [note] version #2: build metadata after + is ignored for precedence
darex [pass] version #3: leading zeros in numeric fields are invalid
darex [note] version #4: pre-release versions sort before the release with the same c
darex [pass] version #5: caret ranges treat 0.x versions differently from 1.x and abo
darex [pass] version #6: a leading v is common in tags but not part of the semver gra
darex [pass] version #7: numeric pre-release identifiers compare numerically, others 
darex [repair] version #8: build metadata after + is ignored for precedence
darex [note] version #9: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
