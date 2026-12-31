# begon

I wrote begon after the third time volumes roster in Dockerfiles broke a release; it is one Python file.

begon - volumes roster for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

The short version: ADD auto-extracts local tar archives while COPY does not. Also, a .dockerignore file controls what reaches the build context.

## Running it

```sh
python -m begon sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- The latest tag is mutable and breaks reproducible builds.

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
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
begon [pass] instruction #1: ADD auto-extracts local tar archives while COPY does not
begon [note] instruction #2: a .dockerignore file controls what reaches the build context
begon [repair] instruction #3: build arguments declared before FROM are only visible to FRO
begon [repair] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
begon [pass] instruction #5: the latest tag is mutable and breaks reproducible builds
begon [note] instruction #6: each RUN line creates a layer, so cleanup in a later line do
begon [repair] instruction #7: ADD auto-extracts local tar archives while COPY does not
begon [pass] instruction #8: a .dockerignore file controls what reaches the build context
begon [pass] instruction #9: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

begon only handles volumes roster for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
