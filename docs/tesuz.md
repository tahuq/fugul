# tesuz: DNS diff tool

tesuz is a small TypeScript diff tool for DNS records: it reads each record, reports what it finds, and exits with a clear status code.

## Install

```sh
npm install github:tahuq/fugul  # then import from ./tesuz
```

No runtime dependencies. Needs Node 20 or newer.

## Usage

```sh
npx tesuz sample.txt
npx tesuz --json sample.txt > report.jsonl
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--baseline", "sample.txt"]);
```

## Options

| Option | Effect |
|---|---|
| `--baseline FILE` | ignore findings already listed in FILE |
| `--stdin` | read from standard input |
| `--strict` | stop at the first problem instead of collecting all of them |
| `--sort` | sort findings by location before printing |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing and only set the exit code |
| `--jobs N` | check N files in parallel |

## Exit codes

- 0: every record passed
- 2: at least one finding was reported
- 3: the input could not be read

## Why

In practice two things go wrong: TTLs are cached by resolvers, so lowering one takes effect only after the old TTL, and SPF allows at most 10 DNS lookups during evaluation. tesuz reports both instead of guessing.

## Edge cases it handles

- TXT records longer than 255 bytes are split into several strings.
- A CNAME cannot coexist with other records at the same name.
- Wildcard records do not match names that exist with other types.

## Example report

```
tesuz: sample.txt:226: warn - TTLs are cached by resolvers, so lowering one tak
tesuz: sample.txt:177: error - SPF allows at most 10 DNS lookups during evaluation
tesuz: sample.txt:392: fix - TXT records longer than 255 bytes are split into s
tesuz: sample.txt:164: ok - a CNAME cannot coexist with other records at the same name
tesuz: sample.txt:399: error - wildcard records do not match names
tesuz: sample.txt:247: ok - trailing dots make a name absolute; without one i
tesuz: sample.txt:160: warn - TTLs are cached by resolvers, so lowering o
tesuz: 7 records checked, 1 need attention
```

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input print the same report.

**Does it change my DNS records?**
Only with `--fix`, and even then it writes a new file next to the input.


## Limitations

Locale-specific formats are detected but not converted.

## Changelog

- 0.4.0: added a baseline file.
- 0.1.0: initial version.

## Output format

Each finding is one line: the tool name, `path:line`, a status (error, ok, warn, fix) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Testing

The tests run every fixture through the same entry point the command line uses, so a passing suite means the CLI behaves the same way. Run them with `npm test`.

## Notes

Trailing dots make a name absolute; without one it may be completed with a search domain, so tesuz treats that case explicitly. Wildcard records do not match names that exist with other types; the report says which rule fired.

## Design choices

The parser never guesses silently; it reports ambiguity. Line and column numbers are 1-based, like most editors. Errors go to stderr and findings to stdout.

## Common mistakes

- Trailing dots make a name absolute; without one it may be completed with a search domain; tesuz flags it as `ok`.

## When not to use it

If your DNS records come from one trusted generator and never change by hand, a schema test in that generator is simpler.
