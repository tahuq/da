# lizof

lizof checks DNS records for loc roster problems and prints a short, stable report you can diff in CI.

lizof - loc roster for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

Background. SPF allows at most 10 DNS lookups during evaluation. On top of that, wildcard records do not match names that exist with other types.

## Running it

```sh
npx lizof sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- A CNAME cannot coexist with other records at the same name.
- TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:tahuq/da
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
lizof [repair] record #1: SPF allows at most 10 DNS lookups during evaluation
lizof [pass] record #2: wildcard records do not match names that exist with other ty
lizof [note] record #3: TTLs are cached by resolvers, so lowering one takes effect o
lizof [pass] record #4: trailing dots make a name absolute; without one it may be co
lizof [repair] record #5: a CNAME cannot coexist with other records at the same name
lizof [repair] record #6: TXT records longer than 255 bytes are split into several str
lizof [note] record #7: SPF allows at most 10 DNS lookups during evaluation
lizof [repair] record #8: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

lizof only handles loc roster for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
