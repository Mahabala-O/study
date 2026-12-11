# study

Tools built for courses and self-learning, deployed as one static site on Vercel.
Every push to `main` redeploys it.

## Layout

```
index.html            the project list (home page)
203b-prep/            203B Prep: accounting + Excel prep for 203B
  index.html          the built app (generated, don't edit by hand)
  files/              case workbooks served for download
  src/                source: template.html, make_xlsx.py, build.py
vercel.json           site config (trailing slashes so relative links work)
```

## Add a project

1. Make a folder, e.g. `stats-review/`, with an `index.html` in it. Plain HTML/CSS/JS works with no build step.
2. Add a `<li>` for it to the list in the root `index.html` (copy the 203B Prep one).
3. Commit and push. Vercel deploys in under a minute.

## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Rebuild 203B Prep

Edit `203b-prep/src/template.html` (or `make_xlsx.py` for the workbooks), then:

```bash
cd 203b-prep/src
python3 make_xlsx.py ../files
python3 build.py
```
