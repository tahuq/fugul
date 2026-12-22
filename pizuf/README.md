# pizuf: merge tool for archives

pizuf is a small Python merge tool for archives: it reads each entry, reports what it finds, and exits with a clear status code.

## Install

```sh
pip install "git+https://github.com/tahuq/fugul#subdirectory=pizuf"
```

No runtime dependencies. Needs Python 3.10 or newer.

## Usage

```sh
python -m pizuf sample.txt
python -m pizuf --json sample.txt > report.jsonl
```

From code:

```python
from main import run

code = run(["--max", "sample.txt"])
raise SystemExit(code)
```

## Options

| Option | Effect |
|---|---|
| `--max N` | stop after N findings |
| `--fix` | write a corrected copy next to the input |
| `--fail-on warn|error` | choose which severity fails the run |
| `--jobs N` | check N files in parallel |
| `--sort` | sort findings by location before printing |
| `--summary` | print only the totals line |

## Exit codes

- 0: every entry passed
- 2: at least one finding was reported
- 3: the input could not be read

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: entries with ../ in the name can write outside the target directory (zip slip), and the central directory at the end of a zip is the authoritative index.

## Edge cases it handles

- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- Timestamps in zip have two-second resolution and no time zone.
- A small archive can expand to a huge size (decompression bombs).

## Example report

```
pizuf: sample.txt:177: warn - entries with ../ in the name can write outside the t
pizuf: sample.txt:331: ok - the central directory at the end of a zip is the authoritative inde
pizuf: sample.txt:250: ok - ZIP file names have no fixed encodi
pizuf: sample.txt:221: ok - timestamps in zip have two-second resolution and no time
pizuf: 4 entrys checked, 1 need attention
```

## FAQ

**Can it run in CI?**
Yes. The exit code is the contract, and `--json` gives one machine-readable finding per line.

**What about very large inputs?**
It streams one entry at a time where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
If you already depend on one, use it. pizuf is for scripts and CI jobs where one small file is easier to audit.


## Limitations

It checks structure, not meaning; a well-formed entry can still be wrong for your use.

## Notes

Tar stores Unix permissions and owners that zip usually does not, so pizuf treats that case explicitly. A small archive can expand to a huge size (decompression bombs); the report says which rule fired.

## Output format

Each finding is one line: the tool name, `path:line`, a status (ok, fix, warn, error) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Changelog

- 0.2.0: sorted findings by location.
- 0.1.0: initial version.

## Testing

Each edge case above has a fixture under `tests/` and a stored expected report; the suite compares them byte for byte. Run them with `python -m pytest`.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Common mistakes

- Tar stores Unix permissions and owners that zip usually does not; pizuf flags it as `error`.

## When not to use it

If your archives come from one trusted generator and never change by hand, a schema test in that generator is simpler.
