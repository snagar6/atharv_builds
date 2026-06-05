# The Maker's Log — setup & how to use it

This is your son's build journal: a simple website that shows a timeline of
everything he makes. You add projects by editing one file. No database, no
login, no framework — just plain files you own forever.

There are three files that matter:

- `index.html`            the website itself (you rarely touch this)
- `entries.json`          the list of projects — THIS is what you edit to add things
- `TEMPLATE-new-entry.txt`  a copy-paste block for adding a new project
- `photos/`               put project photos here

--------------------------------------------------------------------------
## Cloudflare Pages Setup

### GitHub repository

- Repository: https://github.com/snagar6/atharv_builds
- Branch: `main`
- All site files (HTML, JSON, photos) live in the repo root — no subfolders needed.

### How Cloudflare Pages connects to GitHub

1. Created a Cloudflare Pages project and connected it to the `snagar6/atharv_builds` GitHub repo.
2. Build settings:
   - Framework preset: **None**
   - Build command: **(empty)** — there is no build step.
   - Output directory: **/**
3. Added custom domain **atharv-builds.com** via Pages → Custom domains. Cloudflare auto-configured DNS since the domain was purchased there.
4. HTTPS is automatic — no certificate management needed.

Every push to `main` triggers an automatic deployment within seconds.

--------------------------------------------------------------------------
## Development Workflow

1. **Edit locally** — modify `entries.json`, `index.html`, or add photos to `photos/`.
2. **Preview** — run `python3 -m http.server 8000` and open http://localhost:8000.
3. **Commit & push**:
   ```sh
   git add -A && git commit -m "description of change" && git push
   ```
4. **Auto-deploy** — Cloudflare Pages picks up the push and the live site updates in ~10 seconds.

For the most common task (adding a new journal entry), only `entries.json` needs editing. Copy the template from `TEMPLATE-new-entry.txt`, paste as the first item in the array, fill in the fields, and push.

-------------------------------------------------------------------------