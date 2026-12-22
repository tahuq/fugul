# tilid: TLS pretty-printer

tilid is a small Python pretty-printer for TLS certificates: it reads each certificate, reports what it finds, and exits with a clear status code.

## Why

Two details cause most bugs here. First, intermediate certificates must be sent by the server; clients rarely fetch them. Second, public certificate lifetimes are capped and keep getting shorter.

## Usage

```sh
python -m tilid sample.txt
python -m tilid --json sample.txt > report.jsonl
```

From code:

```python
from main import run

code = run(["--max", "sample.txt"])
raise SystemExit(code)
```

## Example report

```
tilid: sample.txt:280: ok - intermediate certificates must be sent by the server; cl
tilid: sample.txt:110: fix - public certificate lifetimes are capped
tilid: sample.txt:339: warn - the subject CN is ignored by modern clients when a SAN e
tilid: sample.txt:353: warn - clock skew on a client makes a fresh certificate look not-yet-val
tilid: sample.txt:142: warn - PEM bundles can hold certificates in any order, but servers expect lea
tilid: sample.txt:43: fix - wildcards cover exactly one label, not sub-subdomains
tilid: sample.txt:89: error - intermediate certificates must be sent by the server;
tilid: 7 certificates checked, 2 need attention
```

## Edge cases it handles

- The subject CN is ignored by modern clients when a SAN extension is present.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

## Install

```sh
pip install "git+https://github.com/tahuq/fugul#subdirectory=tilid"
```

No runtime dependencies. Needs Python 3.10 or newer.

## Options

| Option | Effect |
|---|---|
| `--max N` | stop after N findings |
| `--sort` | sort findings by location before printing |
| `--json` | print findings as one JSON object per line |
| `--fail-on warn|error` | choose which severity fails the run |
| `--quiet` | print nothing and only set the exit code |
| `--stdin` | read from standard input |
| `--color auto|always|never` | control colored output |

## Configuration

```toml
[tilid]
color = false
jobs = false
sort = true
```

Every key mirrors a command-line option; options on the command line win.

## Exit codes

- 0: every certificate passed
- 1: at least one finding was reported
- 2: the input could not be read

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Why not use a bigger library?**
If you already depend on one, use it. tilid is for scripts and CI jobs where one small file is easier to audit.

**What about very large inputs?**
It streams one certificate at a time where the format allows, so memory stays roughly flat.


## Output format

Each finding is one line: the tool name, `path:line`, a status (fix, warn, error, ok) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.2.0: added `--json` output.
- 0.1.0: initial version.

## Notes

Wildcards cover exactly one label, not sub-subdomains, so tilid treats that case explicitly. PEM bundles can hold certificates in any order, but servers expect leaf first; the report says which rule fired.

## Testing

Fixtures are tiny on purpose: one certificate per file, named after the problem it shows. A failing fixture prints a diff of expected and actual output.
