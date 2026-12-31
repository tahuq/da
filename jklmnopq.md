# wupik

I wrote wupik after the third time restart baseline in Dockerfiles broke a release; it is one Python file.

wupik - restart baseline for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/da
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m wupik sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: ADD auto-extracts local tar archives while COPY does not, while build arguments declared before FROM are only visible to FROM lines.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- The latest tag is mutable and breaks reproducible builds.
- A .dockerignore file controls what reaches the build context.

## Questions

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context.

## Sample output

```
wupik [pass] instruction #1: ADD auto-extracts local tar archives while COPY does not
wupik [pass] instruction #2: build arguments declared before FROM are only visible to FRO
wupik [pass] instruction #3: each RUN line creates a layer, so cleanup in a later line do
wupik [repair] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
wupik [pass] instruction #5: the latest tag is mutable and breaks reproducible builds
wupik [note] instruction #6: a .dockerignore file controls what reaches the build context
wupik [pass] instruction #7: ADD auto-extracts local tar archives while COPY does not
wupik [pass] instruction #8: build arguments declared before FROM are only visible to FRO
wupik [pass] instruction #9: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
