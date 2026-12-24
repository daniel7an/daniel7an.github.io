# Tatul Danielyan

Minimal personal website for https://daniel7an.github.io/.

Plain HTML and CSS with no build step and no dependencies. Fonts (`assets/fonts/`) and the news emoji (`assets/emoji/`) are self-hosted, so the page loads nothing from other sites except the visitor-map data. A little inline JavaScript drives the light/dark toggle, the paper clips and their captions, the BibTeX buttons and the visitor map; the content renders without it.

## Preview

Run `python3 -m http.server 8000` and open http://localhost:8000.

## Edit

Edit `index.html` for content and `style.css` for appearance. Keep each news item to one line on desktop: name the thing and link it; details belong in Research or Projects. Add new items at the top: the 7 newest show, and older ones move behind "Show more" automatically. Replace `assets/portrait.jpg` to change the photo. GitHub Pages serves the root of the `main` branch.

## Content sources

- https://arxiv.org/abs/2611.40931 — RoboGrade title, authors, and summary.
- https://arxiv.org/abs/2609.03611 — FailBench title, authors, and summary.
- https://arxiv.org/abs/2608.29284 — Uzbek Legal RAG title, authors, and acceptance status.
- https://www.linkedin.com/in/tatul-danielyan/ — university and study years.
- https://github.com/daniel7an — GitHub profile.
- Site image supplied by Tatul.

The CV button links to `assets/cv.pdf`; replace that file to update it. `404.html` is the page GitHub Pages shows for unknown addresses.

## Reviewing changes before they go live

GitHub Pages publishes only the `main` branch, so work happens on a branch and goes live when its pull request is merged. To look at a branch first, either run it locally (see Preview) or connect the repository to Cloudflare Pages, which posts a preview link on every pull request (no build command, output directory `/`).

## Visitor map

The footer map shows roughly where visitors come from. The dotted land layer is `assets/world-dots.svg`; the dots on top come from a small Cloudflare Worker in `visitor-map/` that stores only a rounded city location and a count per city (no IPs). Each browser is counted at most once every 30 days, and only on https://daniel7an.github.io itself: previews, localhost and automated browsers are not counted. After changing `worker.js`, redeploy it with `npx wrangler deploy` from `visitor-map/`.

One-time setup (free Cloudflare account):

1. `cd visitor-map && npx wrangler login`
2. `npx wrangler kv namespace create VISITS` and paste the printed id into `wrangler.toml`
3. `npx wrangler deploy` and copy the `https://visitor-map.<you>.workers.dev` URL
4. Put that URL in the `data-api` attribute of the `.visitor-map` figure in `index.html`

Until `data-api` is set (or if the Worker is unreachable), the map stays hidden and the footer is empty.
