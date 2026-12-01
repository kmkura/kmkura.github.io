# Kabiru Maitama Kura — academic website

Live at <https://kmkura.github.io>.

A Quarto website, adapted from Daniel S. Quintana's site (MIT licence).
The publication list is generated from `publications.bib` (for example a
Zotero BibTeX export), grouped by year in APA style, with optional badges
(Open access, Data & code, Preprint) from `links.csv`.

## Requirements

- [R](https://cran.r-project.org) with the `knitr` and `rmarkdown` packages
- [RStudio](https://posit.co/download/rstudio-desktop/) (includes Quarto), or [Quarto](https://quarto.org)

## Update the site

1. Open `kmkura.Rproj` in RStudio.
2. Edit the page you want (`index.qmd`, `cv.qmd`, `publications.bib`, …).
3. Click **Build → Render Website** (or run `quarto render` in the Terminal).
4. Upload the changed files **and the `docs/` folder** to GitHub.

GitHub Pages serves the `docs/` folder, so the site only changes after you
render and upload `docs/`.

## Add a publication

Add an entry to `publications.bib` (or re-export from Zotero). To add a
badge, add a row to `links.csv`:

```
citekey,label,url
kura2026ai,Preprint,https://osf.io/xxxxx
```

## Add a blog post

Copy the folder `posts/welcome-to-my-blog`, rename it (e.g.
`posts/my-new-post`), edit `index.qmd` inside it, then render.
