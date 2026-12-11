# Regex Tester

A single-file, offline regular-expression tester that runs entirely in the browser. Type a pattern, paste sample text, and see matches highlighted live — with match details and capture groups.

## Features

- **Live highlighting** — matches are highlighted in the sample text as you type
- **Flags** — toggle `g`, `i`, `m`, `s`, `u` with checkboxes
- **Match details table** — each match with its index and capture groups (`$1`, `$2`, …)
- **8 built-in presets** — Email, URL, Date, Phone, Money, IPv4, Hashtag, Hex color
- **Friendly errors** — invalid patterns show the JavaScript engine's error message
- **Copy regex** — one click copies the current pattern
- **Zero dependencies, zero network** — no data ever leaves the page

## Usage

1. Open `index.html` in any modern browser (or serve it with any static server).
2. Type a regular expression, or click a preset.
3. Paste or edit the test text and watch matches highlight in real time.

## Notes

- The tester uses JavaScript's `RegExp` engine, so syntax follows the ECMAScript spec.
- Zero-length matches are handled safely (no infinite loops).
- Highlighting caps at 500 matches to keep large inputs responsive.
- Works offline — just double-click the file.

## License

MIT
