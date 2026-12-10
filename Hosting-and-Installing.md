# Hosting and Installing

## Run it locally
Open `index.html` in a browser. There is no build step. Scryfall features need internet access.

## Host it on GitHub Pages
GitHub Pages is free for public repositories on a free account. A private repository needs a paid plan.
1. Create a repository and upload everything in the site folder. Keep `.github` and `.nojekyll`.
2. In **Settings**, then **Pages**, set **Source** to **GitHub Actions**.
3. Push to `main`, or run the workflow from the **Actions** tab.
4. Your site appears at `https://<your-username>.github.io/<repo-name>/`.

Alternative: choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and delete the `.github` folder.

Other static hosts such as Cloudflare Pages also work, because the app is a single static page.

## Install as an app
Open the site in Chrome, Edge or Safari and use **Install app** or **Add to Home Screen**. It then works offline, apart from Scryfall.

## Updating
Replace `index.html` and push. If visitors do not see the change, bump the cache name in `sw.js` (for example `card-designer-v2`).
