# ciqax

I wrote ciqax after the third time radian catalog in measured quantities broke a release; it is one TypeScript file.

ciqax - radian catalog for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Running it

```sh
npx ciqax sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: the abbreviation m can mean metre or minute depending on context. Also, floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:tahuq/da
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- US customary and imperial gallons differ by about 20 percent.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
ciqax [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
ciqax [pass] quantity #2: floating-point rounding makes repeated unit conversion drift
ciqax [repair] quantity #3: dimensionless ratios still need a stated base to compare
ciqax [pass] quantity #4: US customary and imperial gallons differ by about 20 percent
ciqax [pass] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
ciqax [repair] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

ciqax only handles radian catalog for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
