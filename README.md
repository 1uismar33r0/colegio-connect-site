# Colegio Connect project page

Static project web page for the Colegio Connect capstone (UPRM, Fall 2026). No build step.

## Contents

- `index.html` — the page
- `screenshots/` — `01`–`11`: main branch (f0c4efe) captured Nov 10, 2026 (Puerto Rico time) against an isolated local stack with synthetic demo data; `12`–`13`: frames from the December local workflow recording (synthetic accounts; the student frame is cropped above the email line)
- Status, results and links reflect Colegio_Connect main at ce9f9b9 (Dec 14, 2026)
- `wireframes/` — four-role wireframes from `docs/Wireframes` on the `Issue-13-Wireframes` branch
- `docs/` — approved proposal and progress report (v4)

## Publish with GitHub Pages

```bash
gh repo create colegio-connect-site --public --source . --push
gh api -X POST repos/1uismar33r0/colegio-connect-site/pages -f "source[branch]=main" -f "source[path]=/"
```

The page will be served at https://1uismar33r0.github.io/colegio-connect-site/ within a few minutes.
