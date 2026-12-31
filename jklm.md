# wewiz

wewiz exists because milli roster on measured quantities kept going wrong in our scripts.

wewiz - milli roster for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

Background. The abbreviation m can mean metre or minute depending on context. On top of that, floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx wewiz sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Dimensionless ratios still need a stated base to compare.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:tahuq/da
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
wewiz [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
wewiz [pass] quantity #2: floating-point rounding makes repeated unit conversion drift
wewiz [pass] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
wewiz [pass] quantity #4: dimensionless ratios still need a stated base to compare
wewiz [note] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
wewiz [pass] quantity #6: US customary and imperial gallons differ by about 20 percent
wewiz [pass] quantity #7: the abbreviation m can mean metre or minute depending on con
wewiz [pass] quantity #8: floating-point rounding makes repeated unit conversion drift
wewiz [repair] quantity #9: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
