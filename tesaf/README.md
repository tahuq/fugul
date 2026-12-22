# tesaf: minifier for log files

tesaf is a small Python minifier for log files: it reads each line, reports what it finds, and exits with a clear status code.

## Install

```sh
pip install "git+https://github.com/tahuq/fugul#subdirectory=tesaf"
```

No runtime dependencies. Needs Python 3.10 or newer.

## Usage

```sh
python -m tesaf sample.txt
python -m tesaf --json sample.txt > report.jsonl
```

From code:

```python
from main import run

code = run(["--json", "sample.txt"])
raise SystemExit(code)
```

## Options

| Option | Effect |
|---|---|
| `--json` | print findings as one JSON object per line |
| `--include GLOB` | only check paths matching GLOB |
| `--fix` | write a corrected copy next to the input |
| `--color auto|always|never` | control colored output |
| `--baseline FILE` | ignore findings already listed in FILE |
| `--jobs N` | check N files in parallel |
| `--max N` | stop after N findings |

## Exit codes

- 0: every line passed
- 1: at least one finding was reported
- 2: the input could not be read

## Why

Multi-line stack traces break line-oriented tools. That alone breaks more pipelines than people expect, and on top of it trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Edge cases it handles

- Log rotation can split one event across two files.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Timestamps come in several formats in the same file once services are mixed.

## Example report

```
tesaf: sample.txt:186: fix - multi-line stack traces break line-oriented tools
tesaf: sample.txt:351: ok - trace IDs may be hex, UUIDs or base64 d
tesaf: sample.txt:90: warn - log rotation can split one event acr
tesaf: sample.txt:245: ok - ANSI colour codes end up in files when a TTY is dete
tesaf: sample.txt:259: warn - timestamps come in several formats in the same file once
tesaf: 5 lines checked, 4 need attention
```

## FAQ

**What about very large inputs?**
It streams one line at a time where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit code is the contract, and `--json` gives one machine-readable finding per line.

**Does it change my log files?**
Only with `--fix`, and even then it writes a new file next to the input.


## Limitations

It checks structure, not meaning; a well-formed line can still be wrong for your use.

## Notes

Time zones are often implied rather than written, so tesaf treats that case explicitly. Timestamps come in several formats in the same file once services are mixed; the report says which rule fired.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no plugin system; one file does one job.

## Testing

Each edge case above has a fixture under `tests/` and a stored expected report; the suite compares them byte for byte. Run them with `python -m pytest`.

## Changelog

- 0.3.0: first public version.
- 0.1.0: initial version.

## Output format

Each finding is one line: the tool name, `path:line`, a status (fix, ok, warn, error) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Common mistakes

- Time zones are often implied rather than written; tesaf flags it as `fix`.

## When not to use it

For one-off checks an editor plugin may be faster; tesaf is built for scripts and CI.
