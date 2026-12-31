# secog

secog is a TypeScript utility that inspects version strings for breaking metrics issues and returns a precise exit code.

secog - breaking metrics for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

The short version: pre-release versions sort before the release with the same core version. Also, a leading v is common in tags but not part of the semver grammar.

## Running it

```sh
npx secog sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:tahuq/da
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N versions |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid.

## Sample output

```
secog [note] version #1: pre-release versions sort before the release with the same c
secog [note] version #2: a leading v is common in tags but not part of the semver gra
secog [pass] version #3: numeric pre-release identifiers compare numerically, others 
secog [repair] version #4: caret ranges treat 0.x versions differently from 1.x and abo
secog [pass] version #5: build metadata after + is ignored for precedence
secog [note] version #6: leading zeros in numeric fields are invalid
secog [repair] version #7: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

secog only handles breaking metrics for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
