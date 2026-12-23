# Rikki Poorna Chandra Rao — Portfolio

A responsive, single-page portfolio for a Java Backend Developer. The layout follows the editorial dark theme, responsive navigation, section reveals, and restrained animated hero treatment of the reference portfolio, with original content and styling for this profile.

## Included

- `index.html` — semantic page content and metadata
- `assets/css/styles.css` — responsive dark theme, copper accents, CSS orbital hero, and reduced-motion support
- `assets/js/main.js` — mobile navigation, scroll reveals, active-section navigation, and email draft form
- `assets/images/` — local visual assets (if present)
- `.nojekyll` — tells GitHub Pages not to run Jekyll processing

The profile photo loads from the GitHub avatar URL supplied by the portfolio owner, with an initials fallback if the image cannot load. The **Download résumé** button points to the Google Drive download URL supplied by the owner; the resume PDF is not stored in this repository.

## Run locally

No build step or package installation is required. Open `index.html` in a browser, or run a local server from the repository root:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Push these files to the root of your GitHub repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose the `main` branch and `/(root)`, then save.
5. GitHub will show the published URL in the Pages settings after deployment.

## Personal details and content

The portfolio uses the owner's resume and public GitHub profile. Featured projects are linked to the original repositories:

- [ParcelFlow](https://github.com/Poornachandra333/ParcelFlow)
- [EventEase](https://github.com/Poornachandra333/EventEase)

Project summaries are aligned with the repositories' current READMEs. No live-demo links or unsupported performance claims are presented.

The contact form opens the visitor's configured email application using a `mailto:` link. It does not submit or store form data on a server.
