# jiangzichen.github.io

Personal site built from my résumé. Single static page — no build step, no dependencies.

## Files
- `index.html` — the whole site (HTML/CSS/JS in one file)
- `resume.pdf` — downloadable résumé, linked from the page

## Before deploying
- GitHub links are already set to `hui-x1ng` / `hui-x1ng.github.io`. If you rename the repo, update the footer link in `index.html` to match.
- Optional: swap the accent colors (`--signal`, `--amber`) at the top of the `<style>` block if you want a different palette.

## Deploy on GitHub Pages
1. Create a new **public** repo on GitHub. Name it `<your-username>.github.io` if you want it at the root domain (e.g. `jiangzichen.github.io`), or any name if you're fine with a `/repo-name/` path.
2. Push these files to the repo's default branch (`main`).
3. On GitHub: **Settings → Pages → Source → Deploy from a branch**, pick `main` and `/ (root)`, save.
4. Wait ~1 minute, then visit the URL GitHub shows on that same Pages settings screen.
