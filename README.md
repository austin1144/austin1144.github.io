# austin1144.github.io

Personal portfolio site for **Austin Kuo** — Senior AI / ML Engineer.

Live at **https://austin1144.github.io/**

## What it is

A single-page, self-contained static site (navy + gold identity matching my CV) covering profile,
experience, skills, selected projects, education and contact. No build step, no framework, no
tracking or external scripts beyond a Google Fonts stylesheet.

## Structure

```
index.html                     # the whole site (HTML + CSS + JS inline)
.nojekyll                      # serve files as-is (skip Jekyll processing)
assets/
  Austin_Kuo_CV.pdf            # downloadable CV
  images/profile.jpg           # profile photo
  images/logos/                # company logos
```

## Editing

Everything lives in `index.html`. Edit it, open it in a browser to check, commit and push to
`main` — GitHub Pages serves it directly.

To refresh the CV, replace `assets/Austin_Kuo_CV.pdf`.
