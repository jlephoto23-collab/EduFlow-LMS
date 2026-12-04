# Deploy EduFlow on Render

EduFlow is a **static site** (HTML/CSS/JS). No server or database is required.

## One-click Blueprint (recommended)

1. Open [Render Dashboard](https://dashboard.render.com)
2. Sign in (GitHub login is fine)
3. Click **New** → **Blueprint**
4. Connect GitHub if prompted, then select **EduFlow-LMS**
5. Blueprint path: `render.yaml` (default)
6. Click **Apply** / **Create resources**
7. Wait for the deploy to finish
8. Open the service URL: `https://eduflow-lms.onrender.com` (or the name Render assigns)

## Manual Static Site

1. **New** → **Static Site**
2. Repo: `jlephoto23-collab/EduFlow-LMS` · Branch: `main`
3. **Build Command:** leave empty or `echo Static site ready`
4. **Publish Directory:** `.`
5. Create Static Site

## After deploy

- Hard-refresh the site once
- Demo logins work from the Sign-in screen (sandbox buttons)
- Data stays in each browser’s `localStorage`
- Pushes to `main` auto-redeploy

## Also live

GitHub Pages: https://jlephoto23-collab.github.io/EduFlow-LMS/
