STUDIO OPR SEBARU — Reviewed GitHub PWA launcher

Replace index.html, manifest.json and sw.js in the GitHub repository root.
Keep the existing icons/ folder (icon-192.png and icon-512.png).

This launcher does NOT embed Apps Script in an iframe. It navigates the
top-level browser to the restricted Apps Script web app so Google DELimA
authentication can run in the browser context.

Apps Script remains restricted to Ministry accounts. Login is expected.
The Apps Script backend is separate and must be updated independently using
STUDIO_OPR_SEBARU_Code_REVISED.txt.

After committing, open the GitHub Pages URL in Safari/Chrome. For iPhone,
remove the old Home Screen shortcut and add it again only after confirming
the updated GitHub page redirects to Apps Script correctly.
