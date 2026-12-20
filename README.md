# Chirag Lamba — Personal portfolio

A personal website introducing my finance and business analytics background, industrial experience, and interest in energy trading.

Live website: [chiraglamba.com](https://chiraglamba.com).

## Project structure

- `public/index.html` — page content and structure.
- `public/style.css` — responsive styles.
- `public/app.js` — project dialogs, academic filters, energy chart and navigation.
- `public/assets/` — graduation photo and favicon.
- `vercel.json` — static hosting configuration.

The site uses plain HTML, CSS and JavaScript. No build or dependency installation is required.

## Local preview

From the repository directory, run:

```powershell
python -m http.server 4173 --directory public
```

Open http://localhost:4173 in a browser.

## Deployment

The deployment target is the Vercel project `chirag-lamba`, in the `chirag-personal-project` team. Its output directory is `public` and its framework preset is Other.

The requested GitHub setup is a private repository named `chirag-lamba-portfolio`, with `main` as the production branch. Connecting that repository to the existing Vercel project will enable automatic deployments for future commits.

The primary domain is `chiraglamba.com`. `www.chiraglamba.com` redirects to it. The fallback Vercel address is https://chirag-lamba.vercel.app.

Manual deployments remain available from this directory:

```powershell
vercel --prod
```

Local Vercel configuration, environment files and dependencies are excluded from version control. The source résumé and academic transcript are not part of this repository.
