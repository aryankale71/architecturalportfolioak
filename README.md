# Aryan Anand Kale — Architectural Portfolio

A responsive, single-page portfolio with section navigation and linked project PDFs.

## Preview locally
Open `index.html` in a browser. For best results, use a local server (VS Code Live Server).

## Publish free with GitHub Pages
1. Sign in to GitHub and create a **Public** repository named `aryan-architectural-portfolio` (or any name you prefer).
2. Because some included PDFs are larger than GitHub’s browser-upload limit, install **GitHub Desktop**. In GitHub Desktop choose **File → Add Local Repository**, select this unzipped portfolio folder, then publish it to the new public repository.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then Save.
5. Wait for GitHub Pages to publish. Your address will look like `https://YOUR-USERNAME.github.io/aryan-architectural-portfolio/`.

## How to update the public website later
Edit `index.html` or replace files in `assets/` and `assets/projects/`, then use GitHub Desktop to commit and push the changes to the **same repository**. GitHub Pages republishes the same website address automatically; you do not need to share a new link.

## Replacing / adding project PDFs
- Keep PDFs inside `assets/projects/`.
- To replace a PDF, upload the new PDF using the same filename, or change its filename and update the matching `href` in `index.html`.
- Project PDF filenames currently used:
  - `military-school-sem4.pdf`
  - `gynac-hospital-sem5.pdf`
  - `landscape-design-sem5.pdf`
  - `clothing-factory-sem6.pdf`
  - `bungalow-working-drawings-sem6.pdf`
  - `interior-design-sem7.pdf`
  - `neighbourhood-design-sem7.pdf`

## Notes
- The first-page cover image is used only in the hero section; the remaining pages use a coordinated warm beige, charcoal and olive palette.
- Profile image and leadership image are included in `assets/`.
- Software marks are displayed as logos (loaded from Simple Icons CDN), not as a text list.
- The website is a static site; no paid hosting or backend is required.
