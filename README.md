# AI ProjecX

The public portfolio of Keir Thompson: software, games and experiments built with AI coding agents.

Live site: https://keirdcs-a1.github.io/ai-projecx/ (GitHub Pages). A Vercel copy is being set up from this same repo; once it is confirmed working it becomes the main address.

## What is in here

- `index.html`, `about.html`, `archive.html`, `trust.html`, `privacy.html`, `terms.html`, `accessibility.html`: the site pages.
- `projects/`: one page per project.
- `play/` and `tools/`: standalone browser apps (Evolution Sandbox, Vaelor, AI Lab Tycoon, Wikipedia Sprint, Tidemark, Monthly Budget Planner, Iran Situation Monitor). Each has `EXPORT-NOTES.md` with its data notes and licences.

Everything is plain static files: no build step, no server, no accounts, cookies or analytics.

## Hosting

- `vercel.json` tells Vercel to serve the files exactly as they are: no framework, no build, pages keep their `.html` addresses. It also adds two standard safety headers.
- `.nojekyll` is for GitHub Pages. Both hosts can run side by side from the same `main` branch.
- Every link in the site is relative, so it works both under `/ai-projecx/` on GitHub Pages and at the root of a Vercel address.

## Preview locally

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000/. The apps need a local server like this; double-clicking their files will not fully work.

## Iran Situation Monitor

The monitor shows a saved snapshot (`tools/iran-monitor/snapshot.json`). It does not update itself. `tools/iran-monitor/examples/snapshot-pages.yml` is an example scheduled job and is not switched on.
