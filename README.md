# Lives of the Righteous — website + PWA

A standalone static educational web app. No Node, npm, database, API key or ChatGPT account is required to use the published website. Includes 8 modules, 100 planned episode records, 16 practice questions, a reference library, bookmarks, local progress, light/dark themes, and the original 60-second trailer with wind ambience. Episode videos are not yet produced. The trailer is bundled (~22 MB). No ads or analytics are included.

## Publish for free using GitHub Pages
1. Download and extract this ZIP. Make a free GitHub account at https://github.com/ and verify your email.
2. Create a **public** repository named `lives-of-the-righteous`. Do not upload the ZIP itself.
3. Open the repository, choose **Add file → Upload files**, and upload the extracted contents (including the `assets` folder with all its files). The `index.html`, `app.js`, `style.css`, `content.js`, `manifest.webmanifest` and `sw.js` must be at the repository root. If your phone cannot upload folders, use a computer or GitHub's Git tools. `.nojekyll` is optional for this site but included; hidden files may require creating it separately.
4. Commit to `main`. Open **Settings → Pages → Build and deployment → Source: Deploy from a branch**. Pick `main` and `/(root)`; Save. When deployment succeeds, GitHub shows your URL, typically `https://YOUR-USERNAME.github.io/lives-of-the-righteous/`. Use the actual URL GitHub provides. Enable Enforce HTTPS if offered.
5. Open the public link on a different device. Android Chrome: menu → Install app or Add to Home screen. iPhone Safari: Share → Add to Home Screen. No Play Store registration is necessary. Install availability varies by browser. First online visit prepares the offline catalogue. Videos and external sources require connectivity.

GitHub's official quickstart: https://docs.github.com/en/pages/quickstart
PWA installability: https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable
Free hosting has usage limits. Large future video libraries should use a suitable external video host, and may eventually require paid storage/bandwidth. Public repository files can be viewed by anyone; never upload passwords, personal data or API keys.

## Preview on a computer
Open `index.html` after extraction for a basic file preview. For the complete local PWA test, open a terminal in the extracted folder and run `python -m http.server 8000`, then visit `http://localhost:8000`. A secure context (HTTPS or localhost) is required for service workers/installability. File previews may not retain progress in all browsers.

## Update episodes yourself
`content.js` is the site's editable data source. `content.json` is a matching reference copy; the site reads `content.js` only. For an episode, find its id, update `summary` with the reviewed script/summary, set `video` to a relative MP4 path (e.g. `assets/ep001.mp4`) or a direct HTTPS MP4 URL, and change `status` from `planned` to `published`. Do not mark as published until a real video and reviewed content exist. YouTube watch links are not direct MP4s and need separate embed support. Add exact source links and check hadith grading/history before publication. Update the corresponding JSON copy if desired. Increment `lor-shell-v1` in `sw.js` (e.g. v2) on every release so installed apps pick up changed content. Commit updates to the same GitHub repository; visitors retain their URL.

## Files
- `index.html`: page structure and accessible navigation
- `style.css`: responsive design and theme
- `content.js`, `content.json`: catalogue, sources, quiz questions and media metadata
- `app.js`: search, filters, bookmarks, quiz scoring, local storage, installation
- `manifest.webmanifest`, `sw.js`: PWA installation and offline shell
- `assets/`: original trailer, poster and generated geometric app icons

## Limitations and editorial policy
This is a static version: no login, secure admin dashboard, server database, cross-device syncing, remote notifications or automatic uploads. Browser storage is local, resettable, and can be exported as JSON (manual backup; no import feature). The offline cache excludes video and external reference pages. Episodes 1–100 are planned, not finished biographies; research links are starting points, not complete authentication. The 16 introductory questions and reference summaries use specific Qur'an and Hadith passages; later historical personalities need careful individual sourcing. The site uses English with Arabic headings, no fictional portraits and no instrument music. The spiritual standing of individuals is not established by this educational catalogue. Review all religious content with a qualified scholar before public release. You retain control of your repository, hosting and future domain. This package is not already publicly deployed.

## Validation in the build environment
JavaScript syntax checks, catalogue counts and IDs, quiz answer indexes, source data consistency, HTML IDs and asset existence checks passed. The bundled video duration was verified as exactly 60 seconds. A full browser integration test was attempted but the environment's managed browser blocked localhost navigation; actual browser installation, offline reload and device playback still need to be checked after deployment.
