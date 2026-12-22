# sulap

With a default limit of 4865 findings, sulap is a single-purpose TypeScript program with no dependencies: point it at a path, read the short report, and use the exit status in scripts.



## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/sulap/releases) and [wiki](https://github.com/fehoz/sulap/wiki)

## Why


## Install

```sh
npm install github:fehoz/sulap
```

No runtime dependencies. Tested with Node 20+.


## Overview

This repository holds sulap, a dependency-free TypeScript helper that makes code map on Markdown files predictable.

sulap: compact md utility for code map (typescript)

- [FAQ](./FAQ.md): common questions about code map

Two details cause most bugs here. First, setext headings (underlined with === or ---) are easy to miss with a regex. Second, CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Usage

```sh
npx sulap input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N files |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Fenced code blocks can use backticks or tildes, and the fence length matters.
- HTML blocks inside Markdown switch the parser into a different mode.
- Heading anchors differ between renderers when titles contain punctuation or emoji.
- Trailing double spaces create hard line breaks that editors often strip.

## FAQ

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Setext headings (underlined with === or ---) are easy to miss with a regex. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Fenced code blocks can use backticks or tildes, and the fence length matters. HTML blocks inside Markdown switch the parser into a different mode. Heading anchors differ between renderers when titles contain punctuation or emoji. Trailing double spaces create hard line breaks that editors often strip.

## Example report

```
sulap: file 1: fix - setext headings (underlined with === or ---) are easy to mis
sulap: file 2: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
sulap: file 3: warn - fenced code blocks can use backticks or tildes, and the fenc
sulap: file 4: fix - HTML blocks inside Markdown switch the parser into a differe
sulap: file 5: warn - heading anchors differ between renderers when titles contain
sulap: file 6: warn - trailing double spaces create hard line breaks that editors 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
