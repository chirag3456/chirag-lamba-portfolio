# Chirag Lamba — Personal portfolio

A personal website introducing my finance and business analytics background, industrial experience, and interest in energy trading. It brings together my academic journey at Macquarie University, operational experience at Visy's Tumut mill, and interest in applying data and AI to practical problems.

Live website: [chiraglamba.com](https://chiraglamba.com).

## What the site includes

- Project stories about spare-parts cost visibility, Copilot Studio automation and my university analytics capstone.
- Academic highlights with filters for finance and analytics subjects.
- An interactive comparison of estimated and projected global data-centre electricity demand, with linked IEA research.
- My graduation photo and links to LinkedIn, GitHub and email.

The project graphics explain the work at a high level. They do not contain internal company datasets or supplier records. External figures are attributed in the site's Sources & context section.

## AI assistance and my contribution

This website was developed with AI assistance through ChatGPT and Codex.

I provided the career history, academic records, photograph, project context and direction for the site. I reviewed the result and requested revisions to its wording, project presentation and links.

AI assisted with the visual design, HTML/CSS/JavaScript implementation, copy editing, source research, GitHub and Vercel setup, and deployment checks. The implementation in this repository reflects that assistance. My professional experience and academic details are based on the information and records I supplied.

This repository documents an AI-assisted workflow for building, publishing and maintaining my personal portfolio.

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

Source: [chirag3456/chirag-lamba-portfolio](https://github.com/chirag3456/chirag-lamba-portfolio), connected to the existing Vercel project.

Pushes to `main` automatically trigger production deployments. Pull requests and other branches receive preview deployments through Vercel's GitHub integration.

To update the website, edit the files in `public/`, commit the changes and push:

```powershell
git add public
git commit -m "Update portfolio"
git push origin main
```

The primary domain is `chiraglamba.com`. `www.chiraglamba.com` redirects to it. The fallback Vercel address is https://chirag-lamba.vercel.app.

Manual deployments remain available from this directory:

```powershell
vercel --prod
```

Local Vercel configuration, environment files and dependencies are excluded from version control. The source résumé and academic transcript are not part of this repository.
