# Gallery Template Editor

A single-page JSON template editor for gallery configurations.

## Local development

This is a static HTML page with no build step. Just open `template-editor.html` directly in a browser, or serve the directory with any static server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/template-editor.html
```

## Deployment

This project is configured for [Vercel](https://vercel.com). The `vercel.json` rewrite maps `/` to `template-editor.html`, so you'll see the editor at the root URL.

To deploy:

1. Push this repo to GitHub.
2. Import the repo at <https://vercel.com/new>.
3. Vercel auto-detects it as a static site — keep all defaults and deploy.

Subsequent pushes to `main` will redeploy automatically.
