# -# എരിവും പുളിയും — Cloudflare Pages build

A static, mobile-first Malayalam reflex game. No backend, database account, build step, or paid service is required.

## Features
- Tamarind (പുളി) vs chilli (മുളക്) reflex gameplay.
- Original rules retained: random target, randomized left/right placement, timed response, three lives, score, combo, best score, sound toggle, and reaction video after mistakes.
- Ten successful answers per level. Each completed level plays an achievement clip before advancing.
- Mixed difficulty: the timer shortens with each level and every fifth round is a speed round.
- Alternating Kerala heritage / backwater environments.
- PWA manifest and service worker; core game assets cache for repeat/offline use. Reaction videos are fetched online when needed and are not guaranteed offline.
- Add MP4s in-browser (private to that browser) or add them to the project folders for every player.

## Reaction video mapping
The two previously supplied clips are included as follows (editable in `game.js`):
- `assets/videos/failure/reaction-01.mp4` and `reaction-02.mp4` — both previously supplied reaction clips; both play after mistakes / at game over.
- `assets/videos/achievement/milestone-celebration.mp4` — a newly created Malayalam celebration motion-graphic with the heroine and “അഭിനന്ദനങ്ങൾ! ലെവൽ പൂർത്തിയായി!” message.

If you want to change which clip plays for which outcome, change the arrays in `VIDEO_LIBRARY` in `game.js`. The two original clips are kept together in the failure pool because they were originally supplied as failure reactions. Add more clips to the relevant folder and list their paths in the matching array. Keep clips reasonably compressed (H.264 MP4, 720p recommended).

## Deploy free on Cloudflare Pages
1. Create a GitHub repository, for example `erivum-puliyum`.
2. Upload the *contents* of this folder to the repository root (so `index.html` is at the root).
3. Sign in to Cloudflare and open **Workers & Pages → Create → Pages → Connect to Git**.
4. Select the repository. Choose **None** as the framework preset; leave build command empty; set build output directory to `/` (or `.` if the dashboard requires a relative path).
5. Deploy. Cloudflare assigns a `*.pages.dev` HTTPS address.

Alternative: use **Direct Upload** in Cloudflare Pages and upload the folder contents.

## Add reaction videos for all players
- Failure clips: `assets/videos/failure/`
- Achievement clips: `assets/videos/achievement/`
- Add each filename to the matching `VIDEO_LIBRARY` array in `game.js`, commit and redeploy.

The Settings screen's file picker stores uploaded clips in IndexedDB on the current device only. It does not upload them to Cloudflare or make them available to other players; use the shared-assets workflow above for that.

## Test locally
Run a local static server from this folder, e.g. `python3 -m http.server 8000`, then open `http://localhost:8000`. Service workers require localhost or HTTPS.

## Notes
- Hosting is free within Cloudflare's current free-plan limits; bandwidth and usage policies can change.
- The supplied reaction clips may contain third-party copyrighted material. Confirm you have permission to publish them publicly before deploying.
- This is a static game. Scores and uploaded local videos are stored per browser; there is no global leaderboard or cross-device account sync.
