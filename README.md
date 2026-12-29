# ZA Reports

An offline-first trip and fuel reporting web application, published as a static GitHub Pages site.

## Included in version 0.1.0
- GPS trip tracking using browser location permission, estimated distance and elapsed time.
- Manual trip entry for journeys without GPS.
- Fuel purchase log in South African rand (ZAR), litres, station and optional odometer.
- Dashboard totals and date-filtered reports.
- CSV exports, printable reports, and JSON backup/restore.
- Browser-local storage and service-worker caching for offline app loading.

## Publish with GitHub Pages
1. Open Settings → Pages.
2. Choose Deploy from a branch.
3. Select branch main and folder /(root), then Save.
4. Wait for the Pages deployment in Actions.
5. Site URL: https://mrnova7777.github.io/ZA-Reports-System/

## Data and GPS limitations
- Records stay in the browser's local storage on this device. There is no cloud sync or multi-user access.
- Export backups regularly. Clearing browser data can erase records.
- GPS requires HTTPS and location permission. Keep the page open while tracking; device battery management may interrupt it.
- GPS distance is an estimate and can be inaccurate with poor reception.
- GPS coordinates are stored locally with GPS trips. This version does not render a street map or upload location data.
- This is a record-keeping tool, not certified fleet tracking, tax, compliance or odometer software.
