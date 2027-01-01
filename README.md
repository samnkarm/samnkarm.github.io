# BhartiyaKarmchari

A static Hindi reading page, published through GitHub Pages. No build step is required.

## Publish the site

GitHub Pages serves this repository from the `main` branch at the root, at
`https://samnkarm.github.io/`. Keep the root `.nojekyll` file so GitHub Pages
publishes assets in underscore-prefixed directories such as `_astro/`.

To publish future edits:

1. Edit site files, then commit and push the changes to `main`.
2. Check the Pages deployment under the **Actions** tab. After it succeeds, visit `https://samnkarm.github.io/`.

The page is prebuilt HTML. Its stylesheet is in `_astro/` because the HTML
references that generated asset path. Keep the stylesheet path and filename in
sync with the `<link rel="stylesheet">` in `index.html`.
