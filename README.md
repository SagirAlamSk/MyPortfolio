# Sagir Alam Sk — Portfolio

A simple static website built with HTML, CSS and JavaScript. No framework or build step required.

**Live Website:** https://myportfolio-psi-olive-28.vercel.app

## Project Structure

```
index.html   the content (text, links, sections)
styles.css   the look (colours, fonts, spacing)
script.js    mobile menu, active nav link, footer year
```

## Run it locally

Double-click `index.html`, or from this folder run:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## How to change things

**Name, headline, intro** — in `index.html`, find the `<!-- HERO -->` comment.

**Email** — search `sagir.codes@gmail.com` in `index.html` (it appears once, in the Contact section) and replace it in both the `mailto:` link and the visible text.

**Links** — search for `github.com/SagirAlamSk` and `linkedin.com/in/sagiralamsk` in `index.html`.

**Projects** — edit the `<!-- PROJECTS -->` section in `index.html`. The portfolio currently highlights Neural Notebook, with its live demo and GitHub repository links. Replace or duplicate the `<article class="project">` block when you have another project to feature.

Only mark a project `Completed` once it really is.

**Learning list** — edit the `<!-- LEARNING -->` section. Each line is `<li><span>Topic</span><em>Level</em></li>`.

**Resume** — put `resume.pdf` in this folder, then uncomment the Resume line in the navigation.

**Colours and fonts** — edit the variables at the top of `styles.css`. Light colours are in `:root`, dark colours in `[data-theme="dark"]` (`--bg`, `--text`, `--accent`, and the font variables).

**Hero side column** — the small Studying / Campus / Currently / Exploring list is the `<aside class="hero-meta">` block in `index.html`. Update "Currently" as your learning changes.

## Deployment

This portfolio is deployed on Vercel and connected to this GitHub repository.

- **Live website:** https://myportfolio-psi-olive-28.vercel.app
- **GitHub repository:** https://github.com/SagirAlamSk/MyPortfolio

Vercel automatically creates a new deployment when changes are pushed to the connected production branch. To update the live website:

```bash
git add .
git commit -m "Update portfolio"
git push
```

You can manage the project and its deployments from the Vercel dashboard.
