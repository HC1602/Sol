SOL PWA — FIRST WORKING VERSION.

Files:
- index.html: app interface and functionality
- manifest.webmanifest: installable PWA metadata
- sw.js: offline shell cache
- icon.svg: app icon

Run locally:
A PWA needs HTTPS or localhost. For a quick local preview, open index.html in a browser (some PWA features require a server).

Deploy to GitHub Pages:
1. Create a new repository, e.g. Sol.
2. Upload all four files to the repository root.
3. In Settings > Pages, deploy from the main branch / root.
4. Open the published HTTPS URL in Chrome.
5. On Android Chrome, use the browser menu > Install app (or Add to Home screen).

Data:
Entries are saved in localStorage in the browser on that device. Export a JSON backup regularly. Importing a backup replaces the current local data.

Important:
This is an initial functional build, not a clinically validated product. Calorie and exercise figures are estimates. Keep a backup before clearing browser data or changing devices.
