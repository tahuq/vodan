# vodan

vodan checks SVG files for embedded scripts and event handlers; this checker is one TypeScript file with no dependencies.

Scans SVG files for script elements, on* event handlers, javascript: links and foreignObject.

## Install

```sh
git clone https://github.com/tahuq/vodan
cd vodan
```

It needs Node.js 22.18 or newer, which runs TypeScript directly; the whole tool is `index.ts`.

## Usage

```sh
node index.ts sample.svg
```

Pass several files at once, or `-` to read standard input. From your own code:

```ts
import { readFileSync } from "node:fs";
import { check } from "./index.ts";

for (const f of check(readFileSync("sample.svg", "utf8"))) console.log(f.line, f.message);
```

## What it checks

- A `<script>` element or an `on...=` event handler attribute.
- A `href` or `xlink:href` pointing to a `javascript:` or `data:text/html` URL.
- A `<foreignObject>` element, which can carry HTML into the drawing.

## Options

| Option | Effect |
|---|---|
| `--json` | print one JSON object per finding |
| `--quiet` | print nothing; only set the exit status |
| `--max N` | stop after N findings |

## Example

Running it on the `sample.svg` file in this repository prints:

```text
sample.svg:2: event handler attribute onclick
sample.svg:3: <script> element
sample.svg:4: javascript: URL in a link
sample.svg:5: <foreignObject> can embed HTML
```

## Exit status

`0` when nothing is found, `1` when there are findings, `2` when a file cannot be read.

## Use in CI

Run `node index.ts <files>` as a build step. The job fails when vodan finds embedded scripts and event handlers in your SVG files, and the log shows each file and line. Add `--json` if another tool reads the output.

## Design

- Findings are sorted by line, so two runs over the same input print the same report.
- Findings go to standard output and errors to standard error.
- No network access, no configuration file and no dependencies; flags only.

## FAQ

**Does it change my files?**
No. vodan only reads its input and never writes to it.

**Can it check many files at once?**
Yes. Pass them all on the command line; the exit status covers the whole run.

## Background

An SVG opened directly in a browser runs its scripts with the origin it is served from. Images loaded with an img tag do not run scripts, but the same file opened directly does. User-uploaded SVGs are a common stored cross-site scripting path. foreignObject lets an SVG embed arbitrary HTML, including forms.

## Limitations

It reads text with patterns; it is a quick screen, not a sanitizer.

## License

MIT. See [LICENSE](LICENSE).
