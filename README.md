# Car Accounts

A single-file Arabic (RTL) web app for tracking a small car-rental business: cars, weekly and monthly rentals, invoices, expenses, transfers and payments. All data stays on the device (localStorage) and can be exported/imported as a JSON backup.

## Files

- `index.html` - the whole app (HTML + CSS + JS, no external dependencies)
- `manifest.json` - web app manifest (name, icons, standalone display)
- `sw.js` - service worker, serves the app offline after the first load
- `icon-180.png`, `icon-192.png`, `icon-512.png` - app icons
- `.nojekyll` - tells GitHub Pages to serve files as-is

## Use it

Open the published link in Safari, tap Share, then "Add to Home Screen". It opens full screen and works offline.

Opening `index.html` directly from the file system also works, but without the home-screen icon, and the browser may clear stored data; keep JSON backups.

## Data

Everything is stored locally in the browser. Use Settings to export a JSON backup, restore one, or reset. The app starts empty; a demo-data button fills it with sample entries you can remove at any time.
