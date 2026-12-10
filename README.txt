ASCEND — Personal Upgrade Dashboard

FILES
- index.html: the complete responsive web app
- manifest.webmanifest: installable web app metadata
- sw.js: offline cache for the app shell
- icon.svg, icon-192.png, icon-512.png: app icons

RUN LOCALLY
1. Open index.html in a modern browser. The main dashboard and progress checklists work.
2. For install/offline features, host it on an HTTPS static site (GitHub Pages, Netlify, etc.).

PUT IT ONLINE WITH GITHUB PAGES
1. Sign in to GitHub and create a new repository, e.g. ascend-dashboard.
2. Upload all four files from this folder to the root of the repository.
3. Open the repository's Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Choose the main branch and /(root), then Save.
6. Wait for GitHub Pages to publish, then open the website URL on your phone or another computer.
7. On mobile, use the browser menu → Add to Home Screen / Install app (wording varies).

PROGRESS ACROSS DEVICES
The website can be opened on any device once hosted. For privacy, it stores checklist progress locally in each browser and does not use an account or cloud database. To move progress to another device, select Export progress on the first device, then Import on the second device and choose the downloaded ascend-progress.json file. Do not share the exported file publicly.

PRIVACY
This app does not upload photos and does not send your checklist data to a server. The AI prompt is copied only when you press Copy prompt. If you choose to upload a photo to another AI service, that upload is handled by that service, not by this website.
