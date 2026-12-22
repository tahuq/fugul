# tihug: minifier for Dockerfiles

tihug is a small Python minifier for Dockerfiles: it reads each instruction, reports what it finds, and exits with a clear status code.

## Why

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. That alone breaks more pipelines than people expect, and on top of it ADD auto-extracts local tar archives while COPY does not.

## Usage

```sh
python -m tihug sample.txt
python -m tihug --json sample.txt > report.jsonl
```

From code:

```python
from main import run

code = run(["--color", "sample.txt"])
raise SystemExit(code)
```

## Example report

```
tihug: sample.txt:112: warn - each RUN line creates a layer, so cleanup in a later l
tihug: sample.txt:329: error - ADD auto-extracts local tar archives
tihug: sample.txt:37: warn - a .dockerignore file controls what reaches the build context
tihug: sample.txt:248: warn - build arguments declared before FROM are only visible to FROM lines
tihug: sample.txt:143: error - shell-form CMD runs under /bin/sh -c and
tihug: sample.txt:6: warn - the latest tag is mutable and breaks reproducible buil
tihug: sample.txt:141: fix - each RUN line creates a layer, so cleanup in a later line does n
tihug: 7 instructions checked, 6 need attention
```

## Edge cases it handles

- A .dockerignore file controls what reaches the build context.
- Build arguments declared before FROM are only visible to FROM lines.

## Install

```sh
pip install "git+https://github.com/tahuq/fugul#subdirectory=tihug"
```

No runtime dependencies. Needs Python 3.10 or newer.

## Options

| Option | Effect |
|---|---|
| `--color auto|always|never` | control colored output |
| `--jobs N` | check N files in parallel |
| `--fix` | write a corrected copy next to the input |
| `--sort` | sort findings by location before printing |
| `--fail-on warn|error` | choose which severity fails the run |
| `--summary` | print only the totals line |
| `--exclude GLOB` | skip paths matching GLOB |

## Configuration

```toml
[tihug]
max_findings = true
fail_on_warn = true
jobs = 161
```

Every key mirrors a command-line option; options on the command line win.

## Exit codes

- 0: every instruction passed
- 1: at least one finding was reported
- 3: the input could not be read

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Can it run in CI?**
Yes. The exit code is the contract, and `--json` gives one machine-readable finding per line.

**Why not use a bigger library?**
If you already depend on one, use it. tihug is for scripts and CI jobs where one small file is easier to audit.


## Changelog

- 0.1.0: added `--json` output.
- 0.1.0: initial version.

## Notes

The latest tag is mutable and breaks reproducible builds, so tihug treats that case explicitly. Shell-form CMD runs under /bin/sh -c and does not receive signals directly; the report says which rule fired.

## Testing

Each edge case above has a fixture under `tests/` and a stored expected report; the suite compares them byte for byte. A failing fixture prints a diff of expected and actual output.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. Line and column numbers are 1-based, like most editors.

## Output format

Each finding is one line: the tool name, `path:line`, a status (fix, error, ok, warn) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Common mistakes

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly; tihug flags it as `error`.
- The latest tag is mutable and breaks reproducible builds; tihug flags it as `ok`.

## When not to use it

For one-off checks an editor plugin may be faster; tihug is built for scripts and CI.
