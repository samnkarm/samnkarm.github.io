# BhartiyaKarmchari

A static Hindi reading page, published through GitHub Pages. No build step is required.

## Publish the site

For the site to appear at `https://samnkarm.github.io/`, the repository must
be named `samnkarm.github.io`. Until it is renamed, its project site is at
`https://samnkarm.github.io/BhartiyaKarmchari/`. GitHub Pages serves these
files from the `main` branch at the repository root.

To publish future edits:

1. To use the root URL, open **Settings → General**, change the repository name to `samnkarm.github.io`, and confirm the rename.
2. Open **Settings → Pages** and select **Deploy from a branch**, branch **main**, folder **/(root)**.
3. Edit site files, then commit and push the changes to `main`.
4. Check the Pages deployment under the **Actions** tab. After it succeeds, visit `https://samnkarm.github.io/`.

The page is prebuilt HTML. Its stylesheet is in `_astro/` because the HTML
references that generated asset path. Keep the stylesheet path and filename in
sync with the `<link rel="stylesheet">` in `index.html`.
