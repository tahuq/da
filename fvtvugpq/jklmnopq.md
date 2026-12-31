# gifiq

gifiq is a TypeScript utility that inspects YAML documents for keyorder overview issues and returns a precise exit code.

gifiq - keyorder overview for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

It is easy to assume this is solved. It is not: YAML 1.1 and 1.2 disagree on octal literals and boolean spellings, while tabs are not allowed for indentation, only spaces.

## Running it

```sh
npx gifiq sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Getting it

```sh
npm install github:tahuq/da
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---.

## Sample output

```
gifiq [pass] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
gifiq [pass] document #2: tabs are not allowed for indentation, only spaces
gifiq [note] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
gifiq [note] document #4: the Norway problem: unquoted NO, off and y become booleans u
gifiq [note] document #5: anchors and aliases can expand exponentially (the billion la
gifiq [note] document #6: a document can hold several streams separated by ---
gifiq [note] document #7: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
gifiq [pass] document #8: tabs are not allowed for indentation, only spaces
gifiq [pass] document #9: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

gifiq only handles keyorder overview for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
