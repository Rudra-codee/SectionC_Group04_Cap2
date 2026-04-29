Deploying the `tableau/` folder to GitHub Pages
----------------------------------------------

This repository includes a GitHub Actions workflow that publishes the contents of the `tableau/` folder to the `gh-pages` branch on every push to `main`.

How it works
- On push to `main`, the action `peaceiris/actions-gh-pages` copies `tableau/` into `gh-pages` and pushes it.

To enable Pages on GitHub (one-time setup)
1. Go to the repository Settings → Pages.
2. Under "Source", choose "gh-pages branch" (root) and save.

Manual deploy (if you prefer)
1. Build locally (not required for static HTML): ensure `tableau/` contains `index.html`.
2. Use the `gh-pages` npm package or push the `tableau/` contents to `gh-pages` branch manually.

Preview locally
```bash
cd tableau
python3 -m http.server 8000
# open http://localhost:8000
```

Notes
- The workflow uses the default `GITHUB_TOKEN` so no extra secrets are required.
- If you want a custom domain, add a `CNAME` file to `tableau/` before the workflow runs.

Deploying on Render.com (optional)
---------------------------------
1. In Render, choose "New" → "Static Site" and connect your GitHub account.
2. Select the repository `Rudra-codee/SectionC_Group04_Uber-Ola-Ride-Analytics` and branch `main`.
3. If Render detects `render.yaml`, it will configure the service automatically. Otherwise set:
	- Build Command: (leave empty)
	- Publish Directory: `tableau`
4. Create the site and enable Automatic Deploys.

Notes about Render
- `render.yaml` in the repo allows infrastructure-as-code; Render will pick up the `tableau` directory as the static site root.
- If you prefer, you can also use a custom Docker/static build and configure environment options in the Render dashboard.
