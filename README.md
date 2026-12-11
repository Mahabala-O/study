# study

Tools built for my courses and for self-learning, deployed as one static site on Vercel.
Every push to `main` redeploys it.

## Layout

```
projects.json          the list of every tool: course, name, description, folder
tools/site.py          builds index.html and the top bar on each page from projects.json
index.html             home page (generated)
<course>/<tool>/       one folder per tool, e.g. 273/model-practice/
  index.html           the page
  src/                 source and build script, where a tool has one (not deployed)
```

| Folder | Tool |
|---|---|
| `201a/formula-guide` | BANA 201A Formula & Problem Guide (built from Markdown in `src/`) |
| `203b/prep` | 203B Accounting & Excel Prep (built from `src/template.html`) |
| `205/blue-playbook` | BANA 205 Blue Simulation Playbook |
| `212/quiz-practice` | BANA 212 Quiz Practice |
| `273/model-practice` | BANA 273 Model Evaluation Practice |
| `273/hotel-project-quiz` | BANA 273 Hotel Project Quiz |
| `279/midterm-practice` | BANA 279 Midterm Practice |
| `279/erd-practice` | BANA 279 ERD & Normalization Practice |
| `career/fair-guide` | Career Fair Employer Guide |

SQL Lab is listed on the home page but lives in its own repo and on the portfolio site.

## Add or rename a tool

1. Put the page at `<course>/<tool>/index.html`. Plain HTML/CSS/JS works with no build step.
2. Add or edit its entry in `projects.json`.
3. Run `python3 tools/site.py` to rebuild the home page and the top bars.
4. Commit and push.

Pages first made as claude.ai artifacts work here as they are. Features that need claude.ai
(progress synced to your account, AI feedback) switch off, and progress is kept in the browser.

## Rebuild a tool with a build step

```bash
# 203B: edit 203b/prep/src/template.html or make_xlsx.py
cd 203b/prep/src && python3 make_xlsx.py ../files && python3 build.py && cd -

# BANA 201A: edit the Markdown in 201a/formula-guide/src/
pip install markdown
cd 201a/formula-guide/src && python3 build.py && cd -

python3 tools/site.py   # always run last: re-adds the top bar
```

## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.
