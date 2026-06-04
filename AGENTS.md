# Agent Instructions — The Maker's Log

## Project overview

A static build-journal website for a child's maker projects. No framework, no build step, no database — just plain HTML + JSON deployed via Cloudflare Pages from GitHub.

## Architecture

| File | Purpose |
|------|---------|
| `index.html` | Single-page app (HTML + inline CSS + inline JS). Rarely needs changes. |
| `entries.json` | Array of journal entries — the primary data file users edit. |
| `TEMPLATE-new-entry.txt` | Copy-paste template for adding entries. |
| `photos/` | Project photos referenced by entries. |

## Key conventions

- **No build step.** No package.json, no bundler — files are served as-is.
- **entries.json** is a flat JSON array, newest entry first.
- Each entry has: `date` (YYYY-MM-DD), `title`, `category`, `story`, `tags` (array), `photo` (path or empty string).
- Valid categories (exact strings): `papercraft`, `lego`, `electronics`, `coding`, `robotics`, `ai`, `other`.
- Photo filenames: lowercase, no spaces, use dashes. Stored in `photos/`.
- The site escapes user content via `esc()` — keep XSS-safe output when modifying rendering.

## Local preview

```sh
cd journal-site
python3 -m http.server 8000
# open http://localhost:8000
```

## Deployment

Push to GitHub → Cloudflare Pages auto-deploys (no build command, output directory `/`).

## Common tasks

### Adding a new entry

1. Copy the template from `TEMPLATE-new-entry.txt`.
2. Paste as the first object in the `entries.json` array.
3. Fill in fields; add photo to `photos/` if applicable.
4. Ensure valid JSON (trailing commas break it).

### Modifying the UI

All markup, styles, and logic live in `index.html`. The `CATEGORIES` object maps category IDs to display labels and dot colors.
