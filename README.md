# Devesh Gote — Personal Site

A 4-page site: Home, Journey, Case Studies, Resume.

## Deploy on GitHub Pages

1. Create a new repo (e.g. `deveshgote.github.io` for a root domain, or any name for a project page).
2. Push all files in this folder to the repo's default branch:
   ```bash
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin <your-repo-url>
   git push -u origin main
   ```
3. In the repo on GitHub: **Settings → Pages → Source → Deploy from branch → main / (root)**.
4. Your site will be live at `https://<username>.github.io/<repo-name>/` (or `https://<username>.github.io/` if the repo is named `<username>.github.io`).

## Structure

```
index.html      — Home
journey.html    — Career story / timeline
work.html       — Interactive case-study diagrams
resume.html     — Web resume + PDF download
assets/
  style.css
  Devesh_Gote_Resume.pdf
```

## Editing content

- Update text directly in the HTML files — no build step required.
- To refresh the downloadable resume, replace `assets/Devesh_Gote_Resume.pdf`.
- Update email / LinkedIn in the `<nav>` and `<footer>` blocks across all four pages.
