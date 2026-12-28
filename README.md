# YT Trend Coach (personal beta)

A private-first Android-friendly Progressive Web App starter.

## Included
- Demo dashboard with clearly fictional sample data
- Live public YouTube video search using YouTube Data API v3
- Scans Free Fire, BGMI, Minecraft, Roblox, Valorant, GTA 5 and Fortnite by default
- Sorts by estimated views per hour and total views
- Basic recommendation briefing and JSON report export
- Stores settings and last report in this browser only
- PWA manifest and service worker for installable/offline app shell

## Important limitations
- This is a starter app, not a hosted service or native APK.
- Live scans require a YouTube Data API key.
- A browser app cannot reliably run scheduled scans while fully closed. Use a repeating Android Clock reminder for now. True automatic next-morning reports need a backend/scheduler, which may have free-tier limits.
- Public view counts are snapshots. They do not reveal retention, watch time, revenue or private analytics.
- Search results are limited by YouTube API quota and are not a complete census of all uploads.

## Run locally
Open `index.html` in a browser for demo mode. For PWA installation, the files must be served over HTTPS (or localhost). A static HTTPS host can serve the app; be aware that a public hosted front-end exposes its source code and any API key used in the browser.

## API key safety
Create a key in Google Cloud, enable YouTube Data API v3, and restrict the key to that API. If hosting publicly, also apply HTTP referrer restrictions to your exact site. Never put private credentials in source code. For stronger protection, use a small backend proxy and keep the key server-side.

## Android install
After hosting on an HTTPS address, open it in Chrome on Android, tap the three-dot menu, then choose Install app (or Add to Home screen).
