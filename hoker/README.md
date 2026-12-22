# hoker: minifier for dates and durations

hoker is a small TypeScript minifier for dates and durations: it reads each timestamp, reports what it finds, and exits with a clear status code.

## Why

In practice two things go wrong: the IANA time zone database changes several times a year, and leap seconds exist in UTC but most systems ignore them. hoker reports both instead of guessing.

## Usage

```sh
npx hoker sample.txt
npx hoker --json sample.txt > report.jsonl
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--color", "sample.txt"]);
```

## Example report

```
hoker: sample.txt:245: error - the IANA time zone database changes several times a year
hoker: sample.txt:149: warn - leap seconds exist in UTC but most systems ignore them
hoker: sample.txt:244: ok - time zone abbreviations like CST are ambiguous across
hoker: sample.txt:244: error - adding a month to January 31 has no single
hoker: 4 timestamps checked, 1 need attention
```

## Edge cases it handles

- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Install

```sh
npm install github:tahuq/fugul  # then import from ./hoker
```

No runtime dependencies. Needs Node 20 or newer.

## Options

| Option | Effect |
|---|---|
| `--color auto|always|never` | control colored output |
| `--exclude GLOB` | skip paths matching GLOB |
| `--stdin` | read from standard input |
| `--jobs N` | check N files in parallel |
| `--quiet` | print nothing and only set the exit code |
| `--include GLOB` | only check paths matching GLOB |

## Configuration

```toml
[hoker]
baseline_enabled = true
strict = false
sort = false
```

Every key mirrors a command-line option; options on the command line win.

## Exit codes

- 0: every timestamp passed
- 1: at least one finding was reported
- 3: the input could not be read

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Can it run in CI?**
Yes. The exit code is the contract, and `--json` gives one machine-readable finding per line.

**How do I silence one finding?**
Add it to a baseline file and pass `--baseline`; the rest of the report is unchanged.

**Which versions are supported?**
Node 20 or newer; nothing else is required.


## Notes

Epoch timestamps can be seconds, milliseconds or microseconds, so hoker treats that case explicitly. ISO 8601 allows week dates and ordinal dates as well as calendar dates; the report says which rule fired.

## Output format

Each finding is one line: the tool name, `path:line`, a status (fix, warn, ok, error) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: added `--json` output.
- 0.1.0: initial version.

## Testing

The tests run every fixture through the same entry point the command line uses, so a passing suite means the CLI behaves the same way. Add a fixture for every bug you fix.

## Common mistakes

- Epoch timestamps can be seconds, milliseconds or microseconds; hoker flags it as `fix`.

## When not to use it

If your dates and durations come from one trusted generator and never change by hand, a schema test in that generator is simpler.
