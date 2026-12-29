# ZA Reports

An offline-first trip and fuel reporting web application, published as a static GitHub Pages site.

## Included in version 0.1.0
- GPS trip tracking using browser location permission, estimated distance and elapsed time, with an editable trip start date and time for vehicles already on the road. GPS distance capture begins when tracking is activated.
- Manual trip entry for journeys without GPS.\n- Driver register with contact and employee ID, plus active/inactive status.\n- Vehicle register with registration, make, model and optional default driver.\n- Mandatory driver and vehicle selection for both GPS and manual trips. Driver name and registration are snapshotted into each trip and included in trip history and CSV exports.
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
- GPS distance is an estimate and can be inaccurate with poor reception. If a trip start time is entered in the past, elapsed time includes the earlier period, but GPS route points and distance are captured only after tracking starts.
- GPS coordinates are stored locally with GPS trips. This version does not render a street map or upload location data.
- This is a record-keeping tool, not certified fleet tracking, tax, compliance or odometer software.

## Demo sign-in and fleet workspaces

This concept demo includes three browser-only accounts:

| Role | Username | Password | Workspace access |
|---|---|---|---|
| Admin | `admin` | `Admin123!` | Main Fleet and Branch 2 |
| Fleet Manager | `manager` | `Manager123!` | Main Fleet |
| Driver | `driver` | `Driver123!` | Main Fleet |

The Admin can switch between the two demo workspaces. Trips, fuel entries, drivers and vehicles are stored separately for each workspace in the current browser. Existing records from the original `za-reports-v1` storage are migrated into Main Fleet the first time the updated app loads. An active GPS trip must be ended before switching workspaces or signing out.

**Demo limitation:** credentials, roles and records are held client-side in browser storage. This is a project demonstration only, not secure authentication, server-enforced permissions, multi-device sync or a production multi-tenant system. Do not use real passwords or sensitive operational data.

## Odometer-based fuel reporting

Fuel entries are linked to a vehicle and require an odometer reading. Mark a fill-up as **Full tank** when the tank has been filled completely. The fuel-efficiency report uses consecutive full-tank readings for the same vehicle (full-to-full method), includes any partial fills between those readings, and calculates:

- Distance travelled between full-tank readings.
- Fuel consumption in litres per 100 km.
- Fuel cost per kilometre.
- Number of valid calculation intervals and detected odometer decreases/resets.

An odometer decrease breaks the calculation interval rather than producing a negative distance. At least two valid full-tank readings are needed. Older fuel entries without a vehicle association are retained in history but are not used for per-vehicle efficiency calculations. Fuel CSV exports include vehicle, odometer and full-tank status.
