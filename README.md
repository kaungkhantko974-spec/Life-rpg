# LIFE RPG PWA — MVP 0.1.0

## Included
- Installable Progressive Web App structure
- Offline cache via service worker (requires HTTPS hosting for service worker/PWA installation)
- English / Myanmar language toggle
- Daily quests with one-time XP rewards
- Overall XP, level and rank progression
- Goals and 50 XP milestone reward
- MMK income / expense log and cash-flow summary
- Local JSON export and restore

## Important: installation needs one initial online setup
Android Chrome only allows service workers and PWA installation from a secure HTTPS website (or localhost). A ZIP opened directly from Downloads (`file://`) cannot install as a PWA.

### Easiest phone-only publishing route
1. Create a free account at GitHub if needed.
2. In Chrome, open GitHub and create a new public repository named `life-rpg`.
3. Upload all files and folders from this ZIP into the repository root.
4. Open repository Settings → Pages.
5. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Open the provided `https://...github.io/life-rpg/` URL in Chrome on Android.
7. Use Chrome menu (⋮) → Install app or Add to Home screen.

Once loaded and cached, the app's core pages work offline. The first visit and initial installation require internet.

## Data and limitations
- Data is stored in browser localStorage on this device; it is not synced.
- Export a JSON backup regularly, especially before clearing Chrome data or changing phones.
- This MVP does not yet include full asset/liability accounting, fitness logs, advanced category ranks, reminders, cloud sync, or encrypted backup.
- Quest XP is awarded once per quest. This version seeds the sample daily quests only on first run; it does not automatically reset them each new day.
- This is a functional PWA MVP, not a native APK.
