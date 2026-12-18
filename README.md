# i18n JSON & SRT QA Checker

A small, free browser tool that compares a source locale JSON file with its translation and flags mechanical problems before release. It also checks `.srt` subtitle files for timing and readability issues.

It's a single `index.html` file with no dependencies, no build step, and no server.

**Live demo:** https://northpine-g03-i18n-qa.pages.dev/checker

## What it checks

**Locale JSON (source vs. target)**

| Check | Severity |
| --- | --- |
| Invalid JSON in either file (reports which side failed to parse) | Error |
| Keys that exist in the source but are missing from the target | Error |
| Target values that are empty or only whitespace | Error |
| Placeholders in the source that are missing in the translation | Error |
| Placeholders in the translation that don't exist in the source | Error |
| Keys that exist in the target but not in the source (stale or leftover keys) | Warning |

Nested objects and arrays are flattened to dotted paths (for example `app.members.invite`), so nested locale files work too.

Recognized placeholder styles include `{{name}}`, `{name}`, `{0}`, ICU-style `{count, plural, ...}`, printf-style `%s`, `%d`, `%1$s`, and Python-style `%(name)s`.

**SRT subtitles**

- Malformed cue blocks and invalid or missing timestamps
- Empty cue text
- Cues where the start time is at or after the end time
- Overlapping cues
- Too many lines per cue (default: 2)
- Lines that are too long (defaults: 42 characters for Latin text, 22 for CJK)
- Reading speed in characters per second (warning above 17 CPS, error above 20 CPS by default)

All SRT thresholds can be changed in the UI.

Results are shown as a table with a PASS/FAIL verdict, and you can copy a Markdown report.

### Limitations

- JSON only. YAML and other formats aren't parsed; convert them to JSON first.
- Duplicate keys aren't detected. `JSON.parse` silently keeps the last occurrence, so a duplicated key won't show up as an issue.
- It checks structure, not language. It won't tell you whether a translation is accurate or natural, and it doesn't replace a human review.

## Privacy

Everything runs in your browser. Your files are pasted into the page and checked locally; nothing is uploaded, and the page makes no network requests.

## Run it locally

```bash
git clone https://github.com/mingyaoxin931-lgtm/i18n-json-qa-checker.git
cd i18n-json-qa-checker
```

Then open `index.html` in any modern browser (double-click it, or run `open index.html` on macOS / `xdg-open index.html` on Linux).

1. Paste your source JSON into **Source JSON** and the translation into **Target JSON**.
2. Click **Run QA Check**.
3. Use **Copy Markdown Report** if you want to paste the results into an issue or PR.

The page has an EN / 中文 interface toggle.

## Sample files

The `samples/` folder has files you can paste in to see what the output looks like:

| File | What it shows |
| --- | --- |
| `en-with-defects.source.json` + `zh-CN-with-defects.target.json` | An empty value, a missing key, missing or renamed placeholders, and extra keys |
| `en-clean.source.json` + `zh-CN-clean.target.json` | A pair that passes |
| `en-nested.source.json` + `es-419-nested.target.json` | Nested keys, a missing key, and placeholder problems |
| `bilingual-with-defects.srt` | Long lines, too many lines, an inverted timestamp, and overlapping cues |
| `bilingual-clean.srt` | A subtitle file that passes |

The page also has **Load Sample** buttons with the same flat JSON and SRT examples built in.

## Need more?

If you also want command-line checks you can run in CI, there's a paid bundle from the same author: the [Northpine i18n QA + Glossary All-in-One Bundle ($19.99)](https://northpinehq.gumroad.com/l/northpine-i18n-qa-glossary-bundle-v1). It includes Python checkers for JSON locale files and SRT subtitles, a 160-term EN / zh-CN / es-419 SaaS glossary, sample fixtures, and a CI/CD guide. This browser tool is free and works on its own.

## License

[MIT](LICENSE) © 2026 Mingyao Xin / Northpine
