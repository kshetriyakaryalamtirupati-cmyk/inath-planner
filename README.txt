INATH — Mobile-first PWA starter

CONTENTS
- index.html: responsive app interface
- app.js: tasks, office targets, campaigns, finance, goals, appearance and backup
- manifest.webmanifest: installable app metadata
- sw.js: offline app-shell cache
- icon.svg: app icon

HOW TO RUN
1. Upload the contents of this folder to any static web host that supports HTTPS.
2. Open the HTTPS URL in Chrome on Android.
3. Use the browser menu > Install app / Add to Home screen.
4. Open INATH once while online. The service worker caches the app shell for offline use.

LOCAL DATA & BACKUPS
- App data is saved in browser localStorage on this device/browser.
- It does not sync to a cloud account.
- Use Settings > Export backup regularly. Restore with the JSON backup.
- Clearing browser/site data can erase the local data.

LIMITATIONS
- This is a functional starter PWA, not a native Android APK.
- Offline shell caching starts after first successful online load.
- Browser notifications require permission. Reliable scheduled notifications while the app is closed are not guaranteed across mobile browsers; use a native wrapper or a supported push/background service for that requirement.
- Calendar integration and recurring reminders are not implemented in this starter.
- Background images are stored locally in browser storage; very large images may exceed browser quota.

PRIVACY
- No third-party analytics, advertising pixels, tracking scripts, or telemetry libraries are included.
- The app does not send planner entries to an external server. Planner data is stored in this browser on this device.
- The service worker only caches the app's own files for offline use; it is not an analytics or user-tracking tool.
- Your browser and hosting provider may independently process technical connection logs; that is outside the app's code.
