# rapih

rapih exists because driver metrics on Dockerfiles kept going wrong in our scripts.

rapih - driver metrics for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/da/releases) and [wiki](https://github.com/tahuq/da/wiki)

## Motivation

The short version: ADD auto-extracts local tar archives while COPY does not. Also, a .dockerignore file controls what reaches the build context.

## Running it

```sh
python -m rapih sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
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
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N instructions |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
rapih [repair] instruction #1: ADD auto-extracts local tar archives while COPY does not
rapih [pass] instruction #2: a .dockerignore file controls what reaches the build context
rapih [pass] instruction #3: the latest tag is mutable and breaks reproducible builds
rapih [note] instruction #4: each RUN line creates a layer, so cleanup in a later line do
rapih [repair] instruction #5: build arguments declared before FROM are only visible to FRO
rapih [note] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
rapih [note] instruction #7: ADD auto-extracts local tar archives while COPY does not
rapih [repair] instruction #8: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

rapih only handles driver metrics for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
