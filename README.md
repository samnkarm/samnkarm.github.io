# BhartiyaKarmchari

A static Hindi reading page, published through GitHub Pages. No build step is required.

## Publish the site

This repository must be named `samnkarm.github.io` for the site to appear at
`https://samnkarm.github.io/`. GitHub Pages serves the files from the `main`
branch at the repository root.

To publish future edits:

1. Edit the site files in this repository.
2. Commit and push the changes to `main`.
3. In GitHub, open **Settings → Pages** and confirm the source is **Deploy from a branch**, branch **main**, folder **/(root)**.
4. Check the Pages build under the **Actions** tab. After it succeeds, visit `https://samnkarm.github.io/`.

The page is prebuilt HTML. Its stylesheet is in `_astro/` because the HTML
references that generated asset path. Keep the stylesheet path and filename in
sync with the `<link rel="stylesheet">` in `index.html`.
