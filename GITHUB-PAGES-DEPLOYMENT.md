# GitHub Pages deployment

This version is static HTML, CSS and JavaScript. It does not use Firebase or any login service.

1. Extract the ZIP.
2. Create a public GitHub repository.
3. Upload all files and folders from this project directly into the repository root. `index.html` must be at the top level.
4. Keep one branch, such as `main`.
5. Open **Settings → Pages**.
6. Select **Deploy from a branch**, choose `main` and `/(root)`, then click **Save**.
7. Open the published URL displayed on the Pages settings screen.

No build command or secrets are required. Note that GitHub Pages only hosts the static website: reports remain in each visitor's own browser storage and are not shared between people or devices.

Official guide: https://docs.github.com/en/pages
