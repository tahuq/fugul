# nozok: HTTP formatter

nozok is a small Python formatter for HTTP exchanges: it reads each request, reports what it finds, and exits with a clear status code.

## Why

Two details cause most bugs here. First, Access-Control-Allow-Origin cannot be '*' when credentials are included. Second, header names are case-insensitive but some proxies still mangle them.

## Usage

```sh
python -m nozok sample.txt
python -m nozok --json sample.txt > report.jsonl
```

From code:

```python
from main import run

code = run(["--summary", "sample.txt"])
raise SystemExit(code)
```

## Example report

```
nozok: sample.txt:44: error - Access-Control-Allow-Origin cannot be '*' when credentials are incl
nozok: sample.txt:179: error - header names are case-insensitive but some proxies still mangle
nozok: sample.txt:53: fix - a CORS preflight is only sent for non-simple methods or headers
nozok: sample.txt:70: ok - a 304 response carries no body, so validat
nozok: 4 requests checked, 3 need attention
```

## Edge cases it handles

- A CORS preflight is only sent for non-simple methods or headers.
- A 304 response carries no body, so validators matter.
- Redirects drop or keep the method depending on the status code.

## Install

```sh
pip install "git+https://github.com/tahuq/fugul#subdirectory=nozok"
```

No runtime dependencies. Needs Python 3.10 or newer.

## Options

| Option | Effect |
|---|---|
| `--summary` | print only the totals line |
| `--baseline FILE` | ignore findings already listed in FILE |
| `--exclude GLOB` | skip paths matching GLOB |
| `--fix` | write a corrected copy next to the input |

## Configuration

```toml
[nozok]
baseline_enabled = false
fail_on_warn = true
color = 292
```

Every key mirrors a command-line option; options on the command line win.

## Exit codes

- 0: every request passed
- 2: at least one finding was reported
- 3: the input could not be read

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Does it change my HTTP exchanges?**
Only with `--fix`, and even then it writes a new file next to the input.

**Does it need network access?**
No. It reads local files or standard input and never opens a connection.


## Notes

Vary: Origin is needed when the allowed origin depends on the request, so nozok treats that case explicitly. Redirects drop or keep the method depending on the status code; the report says which rule fired.

## Output format

Each finding is one line: the tool name, `path:line`, a status (ok, fix, error, warn) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Design choices

Findings are sorted so output is stable. There is no plugin system; one file does one job. Paths in the report are relative to the working directory.

## Changelog

- 0.1.0: sorted findings by location.
- 0.1.0: initial version.

## Testing

Fixtures are tiny on purpose: one request per file, named after the problem it shows. Add a fixture for every bug you fix.

## Common mistakes

- Vary: Origin is needed when the allowed origin depends on the request; nozok flags it as `warn`.

## When not to use it

If your HTTP exchanges come from one trusted generator and never change by hand, a schema test in that generator is simpler.
