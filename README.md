# NEXUS website

Landing page for NEXUS, the low-latency, end-to-end encrypted remote desktop.

- **Repository:** https://github.com/ltnproject/nexus-remote-desktop
- **Downloads:** https://github.com/ltnproject/nexus-remote-desktop/releases

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Self-contained landing page. No build step, no dependencies, no JavaScript. |
| `README.md` | This file. |

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Publishing with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Set **Source** to *Deploy from a branch*.
3. Choose the `main` branch and the `/ (root)` folder, then save.

The page is served at `https://ltnproject.github.io/nexus/`. GitHub Pages on a
private repository requires a plan that includes it; switch the repository to
public if Pages is unavailable.

## Editing

The page uses the same palette as the app (`#0B1020` background, `#6366F1`
accent) so the site and product match. Colors are CSS custom properties at the
top of `index.html`; change them there rather than in individual rules.

Platform cards and both calls to action link to the GitHub Releases page, so
download links keep working when a new version is published.
