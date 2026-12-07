# Olivia Taylor — personal website

Built with [Hugo](https://gohugo.io/) (extended) and published with GitHub Pages.
The site has a homepage plus About, Research, Publications, Teaching and Outreach and Media pages.
Contact details are in the footer of every page.

## Where things live

- `content/_index.md` — the homepage introduction.
- `content/about.md` — the bio (About page).
- `content/research.md`, `content/teaching.md`, `content/outreach.md` — the text of each page.
  `research.md` also holds the research-area tags and the figures shown beside each project.
- `content/publications.md` — the line under the Publications page title.
- `data/publications.yaml` — the publications list.
- `data/talks.yaml` — talks and media (Outreach and Media page).
- `assets/css/style.css` — all colours, spacing and type sizes are set once at the top as design tokens.
- `hugo.toml` — your name, title, email and profile links (used in the footer).
- `assets/images/` — the portrait and research figures.
- `layouts/` — the page templates.

## Preview locally

```powershell
hugo server
```

Then open http://localhost:1313/oliviataylor/ in a browser.

## Publish

Pushing to `main` builds and deploys the site through `.github/workflows/hugo.yml`
(GitHub Pages must be set to deploy from GitHub Actions in the repository settings).
