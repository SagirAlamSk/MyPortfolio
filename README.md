# Sagir Alam Sk — Portfolio

A simple static website: plain HTML, CSS and a little JavaScript. No build step, no dependencies.

```
index.html   the content (text, links, sections)
styles.css   the look (colours, fonts, spacing)
script.js    mobile menu, active nav link, footer year
```

## Run it locally

Double-click `index.html`, or from this folder run:

```
python3 -m http.server 8000
```

then open http://localhost:8000.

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

## Deploy with GitHub + Vercel

1. Create a new repository on github.com (for example `portfolio`).
2. Upload these files, or from this folder run:
   ```
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/SagirAlamSk/portfolio.git
   git push -u origin main
   ```
3. Go to vercel.com, sign in with GitHub, click **Add New → Project**, and import the repository.
4. Leave every setting as default (Framework: *Other*, no build command) and click **Deploy**.
5. Vercel gives you a URL. Every future `git push` redeploys automatically.

Optional: add your live URL to your GitHub profile and LinkedIn.