# Nuclear Narwhals Roster HQ v12.0

## Deploy on GitHub Pages
1. Export a JSON backup from your current Narwhals app. Keep it private.
2. Create a GitHub repository for the app. Extract this ZIP and upload the files inside it to the repository root (including `.nojekyll`). Do not upload your private JSON backup or the preloaded standalone HTML file.
3. In the repository Settings > Pages, choose Deploy from a branch, select `main` and `/ (root)`, then Save. Open the HTTPS URL shown by GitHub Pages once published.
4. On Android, open that URL in Chrome. In Settings & backup, import your saved JSON. Go to Game day. In the app tap Install app, or use Chrome's menu > Install app / Add to Home screen. The exact wording depends on Chrome.
5. Wait for the app to say Offline ready. Before game day, turn on airplane mode, close and reopen the app, and confirm that the roster, lineups and substitutions work. Re-enable your connection afterward.

## Privacy and transfer
The hosting bundle contains no embedded player ratings, notes or complete roster data; it retains the original optimizer's name-specific coaching rules and example lineup templates in source code. GitHub Pages is normally publicly accessible. Do not publish this bundle if you need those names or tactical rules to remain private. Teammates can open the same URL but must import a backup separately; browser data does not sync across devices. Keep regular JSON backups. Clearing site data can remove the roster and game history.

## Updating
Use the same hosting origin and path for future releases. Replace the deployment files and increment the service worker cache version in `sw.js` on each release. The app can offer an update button when a new worker is waiting; apply updates between games. Local data is stored under `narwhals-roster-v12`; v11 data on the same origin is migrated without rebuilding. A v11 backup imported into v12 preserves the saved lineups; older backup formats trigger a rebuild.

## Local testing
Use a local HTTP server (for example `python -m http.server 8000` from the extracted folder), then open `http://localhost:8000`. Service workers require HTTPS or localhost; opening index.html directly from a file does not provide installable PWA behavior.

## Game day
Tap a player to open the substitution sheet, choose a same-gender eligible replacement, and select the duration if needed. Use Next possession to advance the normal queue; the six-down counter and snap logging are optional. Competitive mode is manual. The v11 optimizer is unchanged.
