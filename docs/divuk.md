# divuk: YAML size checker

divuk is a small TypeScript size checker for YAML documents: it reads each document, reports what it finds, and exits with a clear status code.

## Install

```sh
npm install github:tahuq/fugul  # then import from ./divuk
```

No runtime dependencies. Needs Node 20 or newer.

## Usage

```sh
npx divuk sample.yaml
npx divuk --json sample.yaml > report.jsonl
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--color", "sample.yaml"]);
```

## Options

| Option | Effect |
|---|---|
| `--color auto|always|never` | control colored output |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing and only set the exit code |
| `--include GLOB` | only check paths matching GLOB |
| `--fail-on warn|error` | choose which severity fails the run |
| `--summary` | print only the totals line |
| `--max N` | stop after N findings |

## Exit codes

- 0: every document passed
- 1: at least one finding was reported
- 4: the input could not be read

## Why

The tool exists because merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. A related trap is that the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Edge cases it handles

- A document can hold several streams separated by ---.
- Tabs are not allowed for indentation, only spaces.

## Example report

```
divuk: sample.yaml:39: warn - merge keys (<<) are a 1.1 extension that som
divuk: sample.yaml:249: error - the Norway problem: unquoted NO, off and y become booleans under YAML
divuk: sample.yaml:28: ok - a document can hold several streams separated by ---
divuk: sample.yaml:11: error - tabs are not allowed for indentation, onl
divuk: sample.yaml:14: error - anchors and aliases can expand exponentially (the bill
divuk: 5 documents checked, 5 need attention
```

## FAQ

**Which versions are supported?**
Node 20 or newer; nothing else is required.

**What about very large inputs?**
It streams one document at a time where the format allows, so memory stays roughly flat.

**Does it change my YAML documents?**
Only with `--fix`, and even then it writes a new file next to the input.


## Limitations

Locale-specific formats are detected but not converted.

## Testing

Each edge case above has a fixture under `tests/` and a stored expected report; the suite compares them byte for byte. Run them with `npm test`.

## Changelog

- 0.3.0: added `--json` output.
- 0.1.0: initial version.

## Output format

Each finding is one line: the tool name, `path:line`, a status (warn, error, ok, fix) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Design choices

Paths in the report are relative to the working directory. Findings are sorted so output is stable. Line and column numbers are 1-based, like most editors.

## Notes

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings, so divuk treats that case explicitly. Anchors and aliases can expand exponentially (the billion laughs pattern); the report says which rule fired.

## Common mistakes

- Anchors and aliases can expand exponentially (the billion laughs pattern); divuk flags it as `warn`.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings; divuk flags it as `error`.

## When not to use it

If you need to rewrite YAML documents in bulk, use a full parser library; divuk only reports and makes small, safe fixes.
