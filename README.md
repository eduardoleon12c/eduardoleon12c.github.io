# Eduardo León — Engineering Portfolio

Personal engineering portfolio, built with HTML, CSS and vanilla JavaScript. The three pages retain the approved design with v1.1.0 additions; no build step, npm packages, API keys, backend or hosting service configuration is required.

## Project structure

- `index.html` — landing page and professional profile.
- `eng-001.html` — Distributed Infrastructure Monitoring System.
- `eng-002.html` — TeleFireGuardIA.
- `styles.css` — shared responsive layout and visual identity. Edit the variables in `:root` to change the palette, including `--grid-opacity: .08`.
- `main.js` — mobile navigation.
- `assets/` — photographs, architecture diagrams, video and poster.
- `.nojekyll` — serves the static files directly on GitHub Pages.

## Preview locally

Open PowerShell or a terminal in this directory and run:

```powershell
python -m http.server 8000
```

On Windows, if Python is available through the launcher instead, use `py -m http.server 8000`. Open http://localhost:8000 and stop the server with Ctrl+C.

## Publish to GitHub Pages

1. Create a new public repository named `eduardoleon12c.github.io`, with no initial README, license or .gitignore. If it already exists, do not overwrite it; inspect it first.
2. Review all public-facing content, including photographs and video: only publish materials you are authorized to share and retain any required third-party credits.
3. Extract this archive into your local project directory. Ensure `index.html` and `.nojekyll` are at the repository root.
4. In that directory, run:

```bash
git init
git add .
git commit -m "feat: launch engineering portfolio"
git branch -M main
git remote add origin https://github.com/eduardoleon12c/eduardoleon12c.github.io.git
git push -u origin main
```

5. Open the repository's Settings > Pages. Select "Deploy from a branch", then branch `main`, folder `/ (root)`, and Save.
6. Wait for the Pages deployment to complete, then open https://eduardoleon12c.github.io/.

For later edits, commit changes and push to main. Keep the case-study evidence repository separate; this website links to it. GitHub Pages documentation: https://docs.github.com/en/pages/quickstart

## Editing and release checklist

- Keep public site copy in English.
- Check the landing page, both case studies, mobile navigation, image loading, and the video on desktop and mobile.
- Keep the distinction between academic prototype, implemented production project, and future work.
- Before sharing, check media rights, third-party attribution where applicable, and any remaining confidential identifiers.
- The contact section links to GitHub and LinkedIn; no private email address or CV is included.

## v1.1.0 — update notes

- Added Technology Stack (practical experience and current learning).
- Added 16 credentials and courses: six featured, ten in an expandable list. Course titles in Spanish are translated for the English portfolio.
- Added LinkedIn links in the shared navigation and contact section. Individual credential verification links were not provided; the section links to the LinkedIn profile instead.
- To update an existing v1.0.0 checkout, replace index.html, eng-001.html, eng-002.html, styles.css and README.md. All media and JavaScript remain unchanged.
