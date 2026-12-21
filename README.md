# Suhani Patel — Professional Portfolio

A responsive static website with HTML, CSS and vanilla JavaScript, including a downloadable PDF résumé, contact links and selected projects.

## Run locally

Open `index.html` in a browser. No Node.js dependencies, server, build command or API keys are needed.

## Publish with GitHub Pages

1. Create a public, empty repository named `Suhani720.github.io` on GitHub (if that repository already exists, check its contents before replacing anything).
2. Open this extracted folder in VS Code and run the following in Git Bash:

```sh
git init
git add .
git commit -m "Initial portfolio release"
git branch -M main
git remote add origin https://github.com/Suhani720/Suhani720.github.io.git
git push -u origin main
```

3. In the repository settings, open Pages. Choose to deploy from a branch, select main and /(root), and save.
4. After the Pages deployment succeeds, visit https://suhani720.github.io/.

The source contains the photo, contact details and résumé for the public portfolio. Review them before publishing. The external project demos are hosted separately. Call, text and email links use the visitor's device apps.

## Files

- index.html — content and project/contact links
- styles.css — responsive visual styling
- script.js — mobile navigation, case-study toggle, and screenshot dialog
- assets/ — project image, portrait, résumé and favicon
- .nojekyll — serve the static files directly on GitHub Pages
