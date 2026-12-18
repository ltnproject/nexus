# NEXUS website

Landing page for NEXUS, the low-latency, end-to-end encrypted remote desktop.

- **Repository:** https://github.com/ltnproject/nexus-remote-desktop
- **Downloads:** https://github.com/ltnproject/nexus-remote-desktop/releases

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Self-contained landing page. No build step and no framework; one inline script moves the dock highlight. |
| `assets/logo.svg` | NEXUS app icon. Used for the nav mark, the footer mark and the favicon. |
| `assets/screenshots/home.png` | Desktop app home screen (2160×1560). |
| `assets/screenshots/viewer.png` | Desktop session viewer (2160×1560). |
| `assets/screenshots/home-phone.png` | Mobile home screen (780×1688). |
| `assets/screenshots/viewer-phone.png` | Mobile session viewer (780×1688). |
| `README.md` | This file. |

The logo and screenshots are copies of `assets/icon.svg` and `docs/screenshots/*`
in [nexus-remote-desktop](https://github.com/ltnproject/nexus-remote-desktop). If
those change upstream, copy them here again so the site stays in sync.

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

The hero is a full-viewport cinematic stage: an animated CSS aurora, a floating
glass icon dock fixed at the top, a serif `Playfair Display` lockup and a true
ellipse CTA. Fonts come from Google Fonts via `<link>` tags in the document head,
so the page needs a network connection to render in Playfair; without it the
headline falls back to Georgia. Animation is disabled under
`prefers-reduced-motion`.

The page uses the same palette as the app (`#0B1020` background, `#6366F1`
accent) so the site and product match. Colors are CSS custom properties at the
top of `index.html`; change them there rather than in individual rules.

The screenshot section (`.shots`) uses `<figure>` blocks with a caption each. Keep
the exact `width` and `height` attributes on every `<img>`; they reserve layout
space so the page does not jump while images load.

The source section (`#source`) embeds the app repository with a StackBlitz
iframe pointing at `https://stackblitz.com/github/ltnproject/nexus-remote-desktop`.
It uses `?embed=1&view=editor&file=README.md`, so the frame opens the README in
the editor only; the preview is left out because StackBlitz needs cross-origin
isolation headers that GitHub Pages does not send. The frame sits in
`.embed-frame`, which draws the border and panel, and drops to 380px tall under
720px wide.

Platform cards and both calls to action link to the GitHub Releases page, so
download links keep working when a new version is published.
