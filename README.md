# repim: a toolbox of 10 small command-line checkers

repim, the wuligup release, is the jimefac release, is a collection of 10 small, dependency-free command-line tools for structured text: linters, validators and formatters for formats such as DNS, Dockerfiles, HTTP, Markdown, TLS, XML. Each tool lives in its own folder or doc page and can be used on its own.

## Tools

- [zagal](zagal/README.md): Markdown consistency checker
- [tesuz](docs/tesuz.md): DNS diff tool
- [hoker](hoker/README.md): dates and durations minifier
- [nozok](docs/nozok.md): HTTP formatter
- [jimeb](jimeb/README.md): XML statistics CLI
- [tihug](docs/tihug.md): Dockerfiles minifier
- [pizuf](pizuf/README.md): archives merge tool
- [tilid](docs/tilid.md): TLS pretty-printer
- [tesaf](tesaf/README.md): log files minifier
- [divuk](docs/divuk.md): YAML size checker

## Conventions shared by every tool

- Findings go to stdout, one per line, as `tool: path:line: status - reason`.
- Errors go to stderr.
- Exit status 0 means nothing was found, 1 means findings were reported, and a higher number means the input could not be read.
- `--json` prints one JSON object per finding.
- Nothing is rewritten unless `--fix` is passed, and then a new file is written next to the input.

## Quick start

```sh
# Markdown consistency checker
zagal --json input  # zagal is a small TypeScript consistency checker for Markdown
# DNS diff tool
tesuz --json input  # tesuz is a small TypeScript diff tool for DNS records
# dates and durations minifier
hoker --json input  # hoker is a small TypeScript minifier for dates and durations
# HTTP formatter
nozok --json input  # nozok is a small Python formatter for HTTP exchanges
# XML statistics CLI
jimeb --json input  # jimeb is a small TypeScript statistics CLI for XML documents
# Dockerfiles minifier
tihug --json input  # tihug is a small Python minifier for Dockerfiles
# archives merge tool
pizuf --json input  # pizuf is a small Python merge tool for archives
# TLS pretty-printer
tilid --json input  # tilid is a small Python pretty-printer for TLS certificates
# log files minifier
tesaf --json input  # tesaf is a small Python minifier for log files
# YAML size checker
divuk --json input  # divuk is a small TypeScript size checker for YAML documents
```

## Why one toolbox

Small checks are easier to trust than one large framework: each tool here reads one kind of input, reports what it finds, and stops. Keeping them together means they share one output format, one set of exit codes and one test harness, so a CI job can run several of them and read the results the same way.

## Layout

Some tools have a folder with their own README; others are documented as a single page under `docs/`. The code for each tool is one file, so it can be copied into another project without the rest of the toolbox.

## Contributing

Open an issue with the smallest input that shows the problem and the output you expected. New tools are welcome if they do one job and need no dependencies.
