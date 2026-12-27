75 DAY RESET — iPhone-installable web app

FILES
- index.html: the planner application, including the Daily Learning Lab
- Daily Learning Lab: 75 topic ideas across history, languages, science, technology, business, cooking, art, music and practical skills; daily notes and completion tracking
- manifest.webmanifest: app name, icon and install settings
- sw.js: offline service worker
- icons/: app icons

IMPORTANT
This is a Progressive Web App (PWA), not a native App Store application.
For iPhone installation, the files must be hosted at a public HTTPS address.
Opening index.html directly from Files will let you preview it, but will not
enable the full install/offline PWA experience.

DEPLOY WITH GITHUB PAGES (FREE)
1. Create/sign in to a GitHub account.
2. Create a new public repository, e.g. 75-day-reset.
3. Upload all files and folders from this package, keeping the structure.
4. In repository Settings > Pages, choose Deploy from a branch.
5. Select main branch and /(root), then Save.
6. Wait for GitHub Pages to publish the HTTPS URL.

INSTALL ON IPHONE
1. Open the published HTTPS URL in Safari.
2. Tap Share.
3. Choose Add to Home Screen.
4. Enable Open as Web App if shown.
5. Tap Add.
6. Launch 75 Day Reset from your Home Screen.

DATA
Planner entries are saved in browser local storage on that device/browser.
Use Backup > Export backup regularly. Import the JSON backup to restore.
Clearing Safari website data can erase local planner data.
The app works offline after it has loaded and its service worker has cached it.

DATES
The planner covers January 1 through March 16, 2027, inclusive.
