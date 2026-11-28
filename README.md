# Saba's Portfolio

Research, case studies and UX notes by Saba, product designer.

Live site: https://xecsa.github.io/sabas-portfolio/

## Pages

| Page | What it is |
|---|---|
| `index.html` | Home: sticky-note intro and selected work |
| `real-estate-research.html` | Real estate industry design research for Wealth House (Dubai brokerage website) |
| `ux-library.html` | UX Library: User Experience, User Research, After implementation |
| `research/real-estate-ux-research.md` | Plain-text version of the research, for reuse |

## Editing

Static HTML and CSS, no build step. Shared styles live in `assets/styles.css`, shared behaviour (theme toggle, scroll reveal, section nav) in `assets/site.js`.

The site is served by GitHub Pages from the `gh-pages` branch. After changing `main`, update `gh-pages` too:

```bash
git push origin main
git push origin main:gh-pages
```
