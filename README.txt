KSHITIJA — OFFLINE APP
=======================
1) QUICKEST (works offline, no hosting)
   - Put index.html on your phone (Files / Downloads).
   - Open it with Chrome (Android): Files app > index.html > Open with Chrome.
   - Your data is saved in that browser on that phone only.

2) INSTALL LIKE AN APP (recommended, works offline after first open)
   - Create a free GitHub account and a public repository (e.g. my-horizon).
   - Upload ALL files: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png.
   - Settings > Pages > Deploy from branch (main / root). Wait 1-2 minutes.
   - Open https://YOURNAME.github.io/my-horizon/ on your phone in Chrome.
   - Menu (three dots) > Add to Home screen / Install app.
   - Open it once with internet; after that it works offline.
   (Netlify Drop or Cloudflare Pages also work for free: just drop the folder.)

BACK UP YOUR DATA
   - Data lives only on your phone. Open Vault > Export everything weekly and keep the file safe.
   - To move data to another phone or to the Claude version: Vault > Restore.
   - Clearing browser data erases it. iPhone Safari may clear data of sites you do not open for a while; installing to the Home Screen helps.

UPDATING
   - If you replace index.html on GitHub, change 'kshitija-v1' to 'kshitija-v2' in sw.js so phones fetch the new version.
