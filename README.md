# José Lima — Portfolio

Static portfolio site designed to run on GitHub Pages.

## Local preview

Open `index.html` in a browser, or run:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Deploying

The workflow in `.github/workflows/deploy-pages.yml` deploys every push to `main`.

After pushing the repository to GitHub, open **Settings → Pages** and choose **GitHub Actions** as the source. The site will be published at `https://joselalima.github.io/<repository-name>/`.
