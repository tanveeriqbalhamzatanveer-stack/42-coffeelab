# 42 coffeelab — Static Site

A lightweight standalone version of the front page (HTML + CSS + JS).

## Files
- `index.html` — markup
- `styles.css` — design system & layout
- `script.js` — scroll reveals & footer year
- `assets/` — images (`hero.jpg`, `interior.jpg`)
- `.gitignore` — common ignores

## Run locally
Just open `index.html` in your browser, or serve it:
```bash
# Python
python3 -m http.server 8080
# Node
npx serve .
```
Then visit http://localhost:8080

## Deploy to GitHub Pages (free hosting)

1. **Create a new repo on GitHub**, e.g. `42-coffeelab`.
2. From this folder:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<your-username>/42-coffeelab.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Source: `Deploy from a branch` → Branch: `main` / `/ (root)` → Save**.
4. Wait ~1 minute. Your site will be live at:
   `https://<your-username>.github.io/42-coffeelab/`

### Alternative one-click hosts
- **Netlify**: drag-and-drop this folder at https://app.netlify.com/drop
- **Vercel**: `npx vercel` from this folder
- **Cloudflare Pages**: connect the repo, framework preset = `None`, output dir = `/`

## Updating images
Replace files in `assets/` keeping the same filenames, commit and push — GitHub Pages auto-rebuilds.
