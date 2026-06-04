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
## Part 1 — See it on your own computer first (30 seconds)

Because the site loads `entries.json`, double-clicking `index.html` may not
work in every browser (browsers block file loading for safety). The easy fix:

1. Open Terminal on the MacBook.
2. Type:  cd    (with a space after it), then drag the `journal-site` folder
   onto the Terminal window and press Enter.
3. Type:  python3 -m http.server 8000
4. Open a browser to:  http://localhost:8000

You'll see the journal. Press Ctrl+C in Terminal to stop it. This is just for
previewing — you don't need this once it's online.

--------------------------------------------------------------------------
## Part 2 — Put it online (one-time setup)

### Step A — Get the files onto GitHub
GitHub is the free home for the files. It's also what lets the site update
itself when you add a project, and it teaches version control as a bonus.

1. Make a free account at github.com.
2. Create a new repository. Name it anything (e.g. "makers-log"). Keep it
   Public OR Private — both work with Cloudflare. Private is more, well, private.
3. Upload the contents of the `journal-site` folder into the repo. The simplest
   way at first: on the repo page use "Add file" > "Upload files" and drag all
   the files in. (Later you'll learn the cleaner `git push` way — that's the
   skill worth picking up together.)

### Step B — Connect Cloudflare Pages
1. Make a free account at cloudflare.com.
2. In the dashboard, go to:  Workers & Pages  >  Create  >  Pages.
3. Choose "Connect to Git" and pick your GitHub repo.
4. IMPORTANT BUILD SETTINGS — this site has NO build step, so:
      Framework preset:   None
      Build command:      (leave it completely EMPTY)
      Output directory:   /     (a single slash, or leave default)
5. Click "Save and Deploy."

In under a minute you'll get a free address like
   makers-log.pages.dev
That's your live site. It works right now, before you even buy a domain.

### Step C — Watch out for this one trap
Cloudflare sometimes nudges static sites toward its "Workers" product, which
gives you a *.workers.dev address instead of *.pages.dev and a more confusing
setup. If you went through the Pages tab as above you're fine. If you ever see
"workers.dev" where you expected "pages.dev," you started in the wrong place —
delete it and redo via Workers & Pages > Create > Pages.

--------------------------------------------------------------------------
## Part 3 — Point your domain at it (after you buy the domain)

1. Buy the domain (Cloudflare or Porkbun — see our earlier notes). If you buy
   it AT Cloudflare, this step is nearly automatic.
2. In Cloudflare Pages, open your project > "Custom domains" > "Set up a
   domain" > type the domain you bought > follow the prompts.
3. Cloudflare handles the secure-lock (HTTPS) certificate for free, automatically.

Done. The journal now lives at your own address.

--------------------------------------------------------------------------
## Part 4 — Adding a new project (the weekly ritual)

1. Open `TEMPLATE-new-entry.txt`, copy the block, and paste it into
   `entries.json` as the first item in the list (newest on top).
2. Fill in the date, title, category, story, tags, and photo.
3. If there's a photo: drop the image file into the `photos/` folder and set
   the "photo" field to  photos/its-name.jpg
4. Save, then upload the changed file(s) to GitHub (same drag-and-drop as
   before, or `git push` once you've learned it).
5. Within a few seconds Cloudflare rebuilds and the new project appears.

The categories must be one of these exact words:
   papercraft   lego   electronics   coding   robotics   ai   other
(The colored dots and badges are keyed to these.)

--------------------------------------------------------------------------
## A few honest tips for the long haul

- Back it up. Because everything is plain files, "backup" just means keeping a
  copy of the `journal-site` folder somewhere else (an external drive, another
  cloud). GitHub already is a backup, but a second copy of ten years of memories
  is cheap insurance.
- Photos add up. Keep them reasonably sized (a phone photo scaled down to ~1200px
  wide is plenty for a webpage) so the repo stays light over the years.
- Keep the story field honest, not polished. "Broke twice, fixed the wiring" is
  worth more in ten years than "made a robot." The struggle is the story.
- When he's older, the natural next step is learning real `git` instead of
  drag-and-drop uploads. That's the moment this journal quietly becomes his first
  real software workflow.
