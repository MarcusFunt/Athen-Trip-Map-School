# Athen Trip Map School

This repository deploys a simple static page to GitHub Pages containing pre-planned Google Maps embeds.

## How deployment works

- The page content lives in `index.html`.
- A GitHub Actions workflow in `.github/workflows/deploy-pages.yml` deploys the repository root to GitHub Pages whenever code is pushed to `main`.

## First-time setup in GitHub

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Source: GitHub Actions**.
4. Push to `main` (or re-run the workflow) to publish.

After deployment, your site will be available at:

`https://<your-github-username>.github.io/Athen-Trip-Map-School/`
