# Xinyun Liu – Academic Website

A plain HTML/CSS academic homepage for GitHub Pages. No build step.

## Files

- `index.html` – all content (edit the `[...]` placeholders)
- `style.css` – layout and styling (light and dark mode)
- `assets/` – put `photo.jpg` and `cv.pdf` here (create the folder)

## Deploy to GitHub Pages

1. Create a repository named `<your-github-username>.github.io` (public).
2. Upload `index.html`, `style.css`, and the `assets/` folder to the root of the repo, or push with git:
   ```bash
   git init
   git add .
   git commit -m "Initial academic website"
   git branch -M main
   git remote add origin https://github.com/<your-github-username>/<your-github-username>.github.io.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / root → Save.**
4. The site will be live at `https://<your-github-username>.github.io` after a minute or two.

## Updating

Edit `index.html`, commit, and push. GitHub Pages rebuilds automatically.
