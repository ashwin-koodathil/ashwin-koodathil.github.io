# ashwin-koodathil.github.io

Source for my personal portfolio site, served by GitHub Pages at <https://ashwin-koodathil.github.io>.

## Structure

| Path | What it is |
|---|---|
| `index.html` | Home page: profile, experience, skills and contact |
| `style.css` | Shared stylesheet for every page |
| `learnings/` | Learning notes, including a write-up on transformers |
| `study_plans/` | Study plans |
| `images/` | Profile photos |
| `logos/` | Social media and tech stack icons |
| `ashwin_koodathil_resume.pdf` | Résumé linked from the home page |

## Preview locally

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>. The site is plain HTML and CSS with no build step; pushing to `main` publishes it.
