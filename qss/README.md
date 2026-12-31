# vojib

vojib exists because calorie rubric on measured quantities kept going wrong in our scripts.

vojib - calorie rubric for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

Background. The abbreviation m can mean metre or minute depending on context. On top of that, US customary and imperial gallons differ by about 20 percent.

## Running it

```sh
npx vojib sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:tahuq/da
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare.

## Sample output

```
vojib [note] quantity #1: the abbreviation m can mean metre or minute depending on con
vojib [pass] quantity #2: US customary and imperial gallons differ by about 20 percent
vojib [note] quantity #3: floating-point rounding makes repeated unit conversion drift
vojib [note] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
vojib [repair] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
vojib [repair] quantity #6: dimensionless ratios still need a stated base to compare
vojib [note] quantity #7: the abbreviation m can mean metre or minute depending on con
vojib [repair] quantity #8: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

vojib only handles calorie rubric for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
