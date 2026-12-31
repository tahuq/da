# zeceh

I wrote zeceh after the third time readonly tally in Dockerfiles broke a release; it is one Python file.

zeceh - readonly tally for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

Background. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. On top of that, a .dockerignore file controls what reaches the build context.

## Running it

```sh
python -m zeceh sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- ADD auto-extracts local tar archives while COPY does not.
- Build arguments declared before FROM are only visible to FROM lines.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
zeceh [pass] instruction #1: each RUN line creates a layer, so cleanup in a later line do
zeceh [pass] instruction #2: a .dockerignore file controls what reaches the build context
zeceh [note] instruction #3: the latest tag is mutable and breaks reproducible builds
zeceh [repair] instruction #4: ADD auto-extracts local tar archives while COPY does not
zeceh [repair] instruction #5: build arguments declared before FROM are only visible to FRO
zeceh [note] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
zeceh [pass] instruction #7: each RUN line creates a layer, so cleanup in a later line do
zeceh [repair] instruction #8: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

zeceh only handles readonly tally for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
