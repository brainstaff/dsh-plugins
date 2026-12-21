# BrainStaff DSH Plugins

This repository contains the plugin index and icons for BrainStaff DeepSeek Harness plugins.

## Plugin index

`index.json` lists the plugins available to DeepSeek Harness. It currently includes:

- **@brainstaff/dsh-image-base64** — Converts WebP model-request images to base64 PNG for DSH Desktop.
  - Version: `0.1.0`
  - [Plugin repository](https://github.com/brainstaff/dsh-image-base64)

## Repository contents

- `index.json` — plugin metadata and version information.
- `icons/` — icons referenced by the plugin index.
- `README.md` — repository overview and publishing notes.

## GitHub Pages

To publish this repository with GitHub Pages, open **Settings → Pages → Build and deployment → Source** and choose **Deploy from a branch**. Select the `main` branch and the `/(root)` folder, then save. GitHub will build and publish the site at `https://brainstaff.github.io/dsh-plugins/`.

GitHub Pages serves static files. This repository currently contains metadata and an SVG icon, not a complete website; add an `index.html` file or a `docs/` directory with a site if you want a browsable page.
