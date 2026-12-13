# GOAT Record MCH

Offline-first PWA for maternal and child health data collection by UNRWA midwives (Khan Younis, Gaza).

## Files
- `index.html` - main app (AN, PN, FP and Reporting forms, patient registry, appointments, sync)
- `lookup.html` - standalone patient lookup by National ID with a clinical narrative
- `dashboard.html` - supervisor dashboard
- `sw.js` - service worker; bump `CACHE` on every deploy so phones pick up new code
- `manifest.json` - PWA manifest

## Architecture
GitHub Pages (static front end) -> Google Apps Script web app -> Google Sheets.
Records are saved to localStorage first (IndexedDB mirror), then pushed when online.
Non-supervisor pulls are filtered server-side by midwife name (`&mw=`).

## Maintenance notes
- Facility dropdowns all come from `ALL_FACS = HC_LIST.concat(MP_LIST)` in `index.html`. Add a facility to one of those two lists only.
- Each form field's `data-k` must match the Google Sheet header exactly, or the value is saved to the wrong column.
- After deploying, bump the `CACHE` version in `sw.js`.
