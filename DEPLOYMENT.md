# GitHub Pages deployment

## Local verification

```bash
npm install
npm run build
npm run preview
```

Vite uses a relative base (`./`), so the generated site works at GitHub Pages' `/<repository>/` path.

## Publish with GitHub Actions

1. Push the project to GitHub.
2. In **Settings → Pages**, set **Source** to **GitHub Actions**.
3. Push to `main`. The workflow in `.github/workflows/deploy.yml` builds and publishes `dist/`.
