# jimeb: XML statistics CLI

jimeb is a small TypeScript statistics CLI for XML documents: it reads each element, reports what it finds, and exits with a clear status code.

## Usage

```sh
npx jimeb sample.txt
npx jimeb --json sample.txt > report.jsonl
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-on", "sample.txt"]);
```

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: CDATA sections and escaped text are equivalent after parsing, and namespace prefixes are arbitrary; only the URI identifies the namespace.

## Install

```sh
npm install github:tahuq/fugul  # then import from ./jimeb
```

No runtime dependencies. Needs Node 20 or newer.

## Options

| Option | Effect |
|---|---|
| `--fail-on warn|error` | choose which severity fails the run |
| `--strict` | stop at the first problem instead of collecting all of them |
| `--quiet` | print nothing and only set the exit code |
| `--summary` | print only the totals line |
| `--fix` | write a corrected copy next to the input |

## Example report

```
jimeb: sample.txt:163: error - CDATA sections and escaped text are equivalent afte
jimeb: sample.txt:76: ok - namespace prefixes are arbitrary; only the URI identifies th
jimeb: sample.txt:344: warn - attribute order is not significant, so canonical
jimeb: sample.txt:186: fix - whitespace between elements may or may not be signif
jimeb: sample.txt:62: error - external entities can read local files if the
jimeb: sample.txt:28: ok - an XML declaration's encoding must match the actual bytes
jimeb: 6 elements checked, 6 need attention
```

## Edge cases it handles

- Attribute order is not significant, so canonical form needs sorting.
- Whitespace between elements may or may not be significant.
- External entities can read local files if the parser resolves them (XXE).

## Exit codes

- 0: every element passed
- 1: at least one finding was reported
- 4: the input could not be read

## Configuration

```toml
[jimeb]
jobs = true
color = true
baseline_enabled = true
```

Every key mirrors a command-line option; options on the command line win.

## FAQ

**Does it change my XML documents?**
Only with `--fix`, and even then it writes a new file next to the input.

**Which versions are supported?**
Node 20 or newer; nothing else is required.


## Limitations

Very old dialects are read but flagged rather than silently accepted.

## Notes

An XML declaration's encoding must match the actual bytes, so jimeb treats that case explicitly. External entities can read local files if the parser resolves them (XXE); the report says which rule fired.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Testing

The tests run every fixture through the same entry point the command line uses, so a passing suite means the CLI behaves the same way. A failing fixture prints a diff of expected and actual output.

## Output format

Each finding is one line: the tool name, `path:line`, a status (warn, ok, error, fix) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Changelog

- 0.1.0: first public version.
- 0.1.0: initial version.

## Common mistakes

- An XML declaration's encoding must match the actual bytes; jimeb flags it as `ok`.

## When not to use it

For one-off checks an editor plugin may be faster; jimeb is built for scripts and CI.
