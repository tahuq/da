# wezoh

I wrote wezoh after the third time udp glance in DNS records broke a release; it is one TypeScript file.

wezoh - udp glance for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Running it

```sh
npx wezoh sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. TXT records longer than 255 bytes are split into several strings. On top of that, trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:tahuq/da
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- A CNAME cannot coexist with other records at the same name.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name.

## Sample output

```
wezoh [repair] record #1: TXT records longer than 255 bytes are split into several str
wezoh [note] record #2: trailing dots make a name absolute; without one it may be co
wezoh [note] record #3: SPF allows at most 10 DNS lookups during evaluation
wezoh [repair] record #4: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

wezoh only handles udp glance for DNS records. Anything else is left to other tools.
