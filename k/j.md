# zikaf

I wrote zikaf after the third time julian leak in dates and durations broke a release; it is one TypeScript file.

zikaf - julian leak for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

It is easy to assume this is solved. It is not: adding a month to January 31 has no single right answer, while time zone abbreviations like CST are ambiguous across regions.

## Running it

```sh
npx zikaf sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.
- Leap seconds exist in UTC but most systems ignore them.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:tahuq/da
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
zikaf [note] timestamp #1: adding a month to January 31 has no single right answer
zikaf [note] timestamp #2: time zone abbreviations like CST are ambiguous across region
zikaf [pass] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
zikaf [note] timestamp #4: the IANA time zone database changes several times a year
zikaf [repair] timestamp #5: leap seconds exist in UTC but most systems ignore them
zikaf [note] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
zikaf [pass] timestamp #7: adding a month to January 31 has no single right answer
zikaf [note] timestamp #8: time zone abbreviations like CST are ambiguous across region
zikaf [repair] timestamp #9: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

zikaf only handles julian leak for dates and durations. Anything else is left to other tools.
