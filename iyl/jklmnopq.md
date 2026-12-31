# vazoj

vazoj exists because naa tally on DNS records kept going wrong in our scripts.

vazoj - naa tally for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Getting it

```sh
npm install github:tahuq/da
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vazoj sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Also, wildcard records do not match names that exist with other types.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- A CNAME cannot coexist with other records at the same name.
- TXT records longer than 255 bytes are split into several strings.

## Questions

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
vazoj [repair] record #1: TTLs are cached by resolvers, so lowering one takes effect o
vazoj [repair] record #2: wildcard records do not match names that exist with other ty
vazoj [repair] record #3: trailing dots make a name absolute; without one it may be co
vazoj [repair] record #4: a CNAME cannot coexist with other records at the same name
vazoj [note] record #5: TXT records longer than 255 bytes are split into several str
vazoj [note] record #6: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

vazoj only handles naa tally for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
