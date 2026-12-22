# zagal: Markdown consistency checker

zagal is a small TypeScript consistency checker for Markdown files: it reads each file, reports what it finds, and exits with a clear status code.

## Usage

```sh
npx zagal sample.md
npx zagal --json sample.md > report.jsonl
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-on", "sample.md"]);
```

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases, and fenced code blocks can use backticks or tildes, and the fence length matters.

## Install

```sh
npm install github:tahuq/fugul  # then import from ./zagal
```

No runtime dependencies. Needs Node 20 or newer.

## Options

| Option | Effect |
|---|---|
| `--fail-on warn|error` | choose which severity fails the run |
| `--sort` | sort findings by location before printing |
| `--strict` | stop at the first problem instead of collecting all of them |
| `--json` | print findings as one JSON object per line |
| `--exclude GLOB` | skip paths matching GLOB |
| `--stdin` | read from standard input |

## Example report

```
zagal: sample.md:13: warn - CommonMark and GitHub Flavored Markdown disagree on some list and tabl
zagal: sample.md:391: error - fenced code blocks can use backticks or tildes,
zagal: sample.md:13: warn - HTML blocks inside Markdown switch the par
zagal: sample.md:176: ok - setext headings (underlined with ===
zagal: sample.md:164: error - trailing double spaces create hard line brea
zagal: sample.md:294: ok - heading anchors differ between renderers
zagal: 6 files checked, 6 need attention
```

## Edge cases it handles

- HTML blocks inside Markdown switch the parser into a different mode.
- Setext headings (underlined with === or ---) are easy to miss with a regex.
- Trailing double spaces create hard line breaks that editors often strip.

## Exit codes

- 0: every file passed
- 1: at least one finding was reported
- 4: the input could not be read

## Configuration

```toml
[zagal]
baseline_enabled = 492
strict = 11
color = true
```

Every key mirrors a command-line option; options on the command line win.

## FAQ

**Can it run in CI?**
Yes. The exit code is the contract, and `--json` gives one machine-readable finding per line.

**Does it need network access?**
No. It reads local files or standard input and never opens a connection.

**Which versions are supported?**
Node 20 or newer; nothing else is required.

**How do I silence one finding?**
Add it to a baseline file and pass `--baseline`; the rest of the report is unchanged.


## Limitations

It checks structure, not meaning; a well-formed file can still be wrong for your use.

## Notes

Heading anchors differ between renderers when titles contain punctuation or emoji, so zagal treats that case explicitly. Trailing double spaces create hard line breaks that editors often strip; the report says which rule fired.

## Changelog

- 0.1.0: added `--json` output.
- 0.1.0: initial version.

## Output format

Each finding is one line: the tool name, `path:line`, a status (fix, error, ok, warn) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. There is no plugin system; one file does one job.

## Testing

The tests run every fixture through the same entry point the command line uses, so a passing suite means the CLI behaves the same way. Add a fixture for every bug you fix.

## Common mistakes

- Heading anchors differ between renderers when titles contain punctuation or emoji; zagal flags it as `warn`.
