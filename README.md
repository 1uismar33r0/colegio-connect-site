# Colegio Connect project page

Static project web page for the Colegio Connect capstone (UPRM, Fall 2026). No build step.

## Contents

- `index.html` — the page
- `demos/` — four role recordings (moderator, office staff, company, student) from one connected local run on Dec 14, 2026 (`frontend/demo-local/recordings/roles-2026-12-14-16-48` in the main repo), synthetic accounts only, with a poster frame for each
- Status, results and links reflect Colegio_Connect main at ce9f9b9 (Dec 14, 2026)
- `wireframes/` — four-role wireframes from `docs/Wireframes` on the `Issue-13-Wireframes` branch
- `docs/` — approved proposal and progress report (v4)

## Publish with GitHub Pages

```bash
gh repo create colegio-connect-site --public --source . --push
gh api -X POST repos/1uismar33r0/colegio-connect-site/pages -f "source[branch]=main" -f "source[path]=/"
```

The page will be served at https://1uismar33r0.github.io/colegio-connect-site/ within a few minutes.
