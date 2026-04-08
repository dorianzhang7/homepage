# Zhang Qi Personal Homepage

## Local Preview

- `npm run dev`
- Open `http://127.0.0.1:3000`

## GitHub Pages

This repo is ready for GitHub Pages deployment.

Files used for deployment:

- `index.html`: homepage entry
- `.nojekyll`: disables Jekyll processing
- `.github/workflows/deploy-pages.yml`: automatic Pages deployment workflow

### Publish Steps

1. Create a GitHub repository.
2. Push this project to the `main` branch or `master` branch.
3. In GitHub, open `Settings` -> `Pages`.
4. Under `Build and deployment`, choose `GitHub Actions`.
5. Push again if needed, or wait for the workflow to finish.
6. Your homepage will be available at:

```text
https://<your-github-username>.github.io/<repository-name>/
```

If you name the repository `<your-github-username>.github.io`, then the homepage URL becomes:

```text
https://<your-github-username>.github.io/
```

## Main Files

- `zhang_qi_portfolio.html`: editable source file
- `index.html`: GitHub Pages entry file
- `public/index.html`: local static server entry file
- `DEPLOY_PORTFOLIO.md`: extra deployment notes
