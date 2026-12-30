## Version 0.4.7 deeper cabinet drawer construction

- Added visibly recessed dark drawer cavities with inner bevels.
- Added substantial raised drawer fronts with metallic faces, lower depth and cast shadows.
- Drawers now pull substantially forward in perspective on hover/focus instead of shifting only a few pixels.
- Preserved folder reveal timing, page-turn selection, navigation and login-card animation.
- Service-worker cache refreshed to `za-reports-v61`.

## Version 0.4.6 sequential cabinet opening

- On hover or keyboard focus, the cabinet drawers slide outward first.
- The folder stacks reveal only after the drawer-opening motion, with a short stagger between drawers.
- Touch devices retain immediately accessible folders.
- Existing folder selection, page-turn animation and navigation are preserved.
- Service-worker cache refreshed to `za-reports-v60`.

## Version 0.4.4 folder page-turn animation

- Increased contrast and weight of all seven folder labels for clear readability.
- Changed folder extraction and return motion to a perspective page-turn, rotating around the folder's left edge as it pulls out and slides back into its drawer.
- Preserved the two-drawer cabinet, existing section navigation and login-card animation.
- Updated the service-worker cache to `za-reports-v58`.

## Version 0.4.3 two-drawer filing cabinet navigation

- Replaced the flat navigation strip with one centred, two-drawer filing cabinet.
- Added seven named folders across Operations and Management drawers.
- Folder tabs reveal from inside the drawers on hover/focus, and the selected folder pulls forward when its section opens.
- Preserved the existing section IDs, tab data attributes, role restrictions and navigation behaviour.
- Updated the service-worker cache to `za-reports-v57`.

## Version 0.3.17 balanced header sizing

- Increased the brand emblem and ZA Reports title to a more readable scale.
- Enlarged the analog clock, live time and date while keeping them aligned in the compact header.
- Restored comfortable sizing to connection status, account badge, workspace selector and sign-out control.
- Increased backup toolbar text and button size slightly without bringing back the previous large empty gaps.
- Retained responsive sizing for mobile and tablet widths.
- Updated service-worker cache to `za-reports-v36`.

## Version 0.3.16 compact professional header

- Reduced the top header height, logo size, title size and excess padding.
- Balanced brand identity, live clock/date and account/workspace controls in a single aligned header on desktop.
- Reflowed account controls cleanly below the brand/clock row on smaller screens.
- Moved backup/import actions into a compact utility toolbar and retained the local-save note without a separate tall clock block.
- Tightened the spacing before the main navigation.
- Updated service-worker cache to `za-reports-v35`.

## Version 0.3.15 dashboard function search

- Added a dashboard search field to find app functions by their visible section names or related text.
- Search results identify their destination tab; selecting a result opens that tab, scrolls to the matching section and briefly highlights it.
- Includes nested tools such as Vehicle safety inspections, pit stops and breakdown capture.
- Search respects the Driver role's hidden fleet registry.
- Added keyboard support: Enter opens the top result and Escape clears the search.
- Updated service-worker cache to `za-reports-v34`.

## Version 0.3.14 workspace and tab reorganisation

- Dashboard is now an overview and quick-navigation landing page, not a second place to enter trips, fuel or browse trip history.
- Trips now contains the GPS trip tracker, manual trip entry, GPS route capture and the single trip history list.
- Fuel now contains the South African fuel-price demo panel, quick fuel entry, fuel history and fuel-efficiency reporting.
- Fleet combines driver/vehicle registration and imports with inspections, maintenance, documents, tyres, operating expenses, incidents, dispatch/deliveries and spare-parts inventory. Driver demo users retain the previous restriction on the driver/vehicle registry.
- Planning contains route estimates and fleet scheduling/bookings.
- Customers & Finance contains the customer directory, contact history, invoicing/payments and profitability snapshot.
- Reports contains period-based trip/fuel reporting and monthly operating-cost trends.
- Removed the duplicate dashboard recent-trip table so trip history has one home.
- Removed the duplicate legacy `saveDeliveryImages` declaration. Delivery images now use the same before/after-aware save path rather than being overwritten by an older unlabelled helper.
- Updated service-worker cache to `za-reports-v33`.

## Version 0.3.13 Planning & Finance vertical layout

- Changed every Planning & Finance panel, nested section, summary grid and form to a single full-width column at all screen sizes.
- Stacked all input fields vertically to prevent side-by-side controls from colliding in narrow or half-screen layouts.
- Kept wide data tables inside their own horizontal scroll areas.
- Updated service-worker cache to `za-reports-v32`.

## Version 0.3.12 checkbox hover refinement

- Prevented the general text-field hover treatment from drawing an extra outline around checkboxes.
- Standardised checkbox dimensions and accent colour while retaining native checked-state behaviour.
- Kept a clear keyboard-only focus indicator for accessibility.
- Updated service-worker cache to `za-reports-v31`.

## Version 0.3.11 responsive stacked navigation tabs

- Fixed navigation tab collisions at half-screen and mobile widths by switching the tab bar to a vertical, full-width list below 900px.
- Allowed longer tab labels to wrap cleanly while preserving the horizontal desktop navigation.
- Updated service-worker cache to `za-reports-v30`.

## Version 0.3.10 responsive Planning & Finance layout

- Fixed half-screen and tablet-width layout by stacking the Planning & Finance two-column panels before they become cramped.
- Constrained planning cards and grid children to their available width so tables cannot force neighbouring panels to overlap.
- Kept wide tables horizontally scrollable inside their own cards; compacted planning forms on narrow screens.
- Updated service-worker cache to `za-reports-v29`.

## Version 0.3.9 unified button palette

- Recoloured all standard action buttons to a restrained slate-glass finish.
- Kept primary/save actions in a solid muted teal glass finish and danger actions in muted burgundy.
- Replaced bright turquoise-blue active navigation styling with a calm slate-glass selected state.
- Updated service-worker cache to za-reports-v28.

## Version 0.3.8 save button styling

- Replaced the bright multi-colour primary/save button gradient with a consistent solid teal-glass finish.
- Added subtle glass highlights, restrained glow, and matching hover/pressed states.
- Updated the service-worker cache to za-reports-v27.

## Version 0.3.7 analog and digital clock

- Added a visible analog clock face with moving hour, minute and second hands above the dashboard date.
- Kept the adjacent digital time in 24-hour `HH:MM:SS` format; both clocks use the device's local time and update every second.
- Service-worker cache updated to `za-reports-v26`.

## Version 0.3.6 live clock

- Added a live local-time clock above the dashboard date, using a 24-hour `HH:MM:SS` display.
- Clock and date refresh automatically every second and use the device's local timezone.
- Service-worker cache updated to `za-reports-v25`.

## Version 0.3.5 navigation motion

- Added a smooth active-tab arrival effect with a subtle animated accent underline.
- Added short, restrained transitions when switching between dashboard sections, with a gentle stagger on content cards.
- Added hover lift feedback for cards and improved visible keyboard focus on tabs.
- Respects reduced-motion preferences by disabling the new animations when requested.
- Service-worker cache updated to `za-reports-v24`.

## Version 0.3.4 futuristic glass interface

- Introduced a deep navy, glass-panel visual system with translucent surfaces, soft backdrop blur, layered highlights, and restrained blue/violet ambient lighting.
- Refined navigation, buttons, form controls, metrics, status pills, tables, dialogs, and the sign-in panel to match the new futuristic fleet-console aesthetic.
- Kept dark input surfaces and high-contrast text for readability; respects reduced-transparency and reduced-motion preferences.
- Service-worker cache updated to `za-reports-v23`.

## Version 0.3.3 border refinement

- Unified border treatment across cards, forms, buttons, tabs, tables, dialogs, and supporting panels.
- Added softer layered edges, subtle inset highlights, clearer hover/focus borders, and restrained depth for a more cohesive fleet-management interface.
- Service-worker cache updated to `za-reports-v22`.

## Version 0.3.2 dropdown refinement

- Refined all native select controls with consistent dark surfaces, clearer dropdown indicators, improved spacing, readable option lists, and matching hover, focus, and disabled states.
- Applied the same styling to the workspace selector and retained native select behaviour for accessibility and keyboard interaction.
- Service-worker cache updated to `za-reports-v21`.

# ZA Reports

ZA Reports is an offline-first fleet trip, fuel and logistics record-keeping web app published through GitHub Pages.

## Version 0.3.1 features

### Manual trip locations and distance
- Trip tracker now captures a starting location and destination.
- Choose automatic GPS distance tracking or manual location-to-location distance entry.
- Manual mode supports trips where GPS is unavailable or a route distance is already known; trip duration and odometer capture remain available.
- Trip exports retain the entered locations, distance and distance source.
- Manual distance should be the actual route/road distance, not straight-line distance.

## Version 0.3.1 features

### Trip breakdown reporting
- Manual and GPS trips can record whether a breakdown occurred.
- Capture breakdown location, start time, return-to-road time, problem and assistance/repair action.
- Downtime is calculated from the recorded start/end timestamps; an empty end time remains an open/ongoing breakdown.
- Report-period breakdown register and trip CSV fields include downtime and response details.
- This is a trip log, not an emergency response or roadside assistance service.

### Planning, customers and finance
- Customer directory with contact details and a dated contact-history / follow-up log.
- Route estimate planner using entered coordinates and straight-line distance. It is not turn-by-turn road routing.
- Fleet scheduling calendar-style booking register for jobs, dates, drivers and vehicles, with unsafe vehicle checks.
- Spare parts and consumables inventory with reorder thresholds.
- Customer invoice and payment register with duplicate invoice number checks and outstanding balances. It is a record-keeping demo, not tax-compliant invoicing or payment processing.
- Monthly fuel, maintenance and operating cost trends.
- Indicative fleet contribution snapshot comparing recorded invoice revenue with recorded fuel, maintenance and operating expenses. It excludes unrecorded costs and accounting/tax treatment.
- Planning data CSV export. These records are included in JSON backups.

### Fuel price source transparency
- The fuel-price panel links to official DMPR and CEF sources. Placeholder rates remain explicitly labelled and are not live prices; automatic official feed integration is not yet connected. DMPR publishes monthly regulated price adjustments and CEF provides daily indicative data.

### Trip odometer and pit-stop capture
- Manual trip reports can record starting/ending odometer readings and multiple pit stops with location, arrival and departure times.
- GPS trips capture starting odometer, require an ending odometer before closing, and allow pit stops to be logged during the active trip.
- Trip reports include a consolidated fleet odometer history across trips, fuel, inspections, maintenance and tyre records. Trip CSV exports include odometer start/end, odometer distance, and pit-stop locations/times. Existing records without these fields remain readable and show as not recorded.

## Version 0.2.5 features

### Bulk driver and vehicle lists
- Downloadable CSV templates and exports of current driver and vehicle lists for spreadsheet-based bulk editing. Re-import updates existing drivers by ID/name and vehicles by registration, while adding new rows.
- Import multiple drivers (name, driver ID, phone) and vehicles (registration, make, model, optional default driver) in one operation.
- Duplicate/blank rows are skipped; vehicle default drivers are matched against existing driver names or IDs. Unmatched names are reported and the vehicle is still imported without a default driver.
- Existing single-record registration remains available. CSV import is a demo convenience and does not validate official fleet or identity records.

### Driver performance overview\n- Automatically derived driver snapshot showing trip count, recorded distance, assigned and delivered jobs, delivery rate and linked incidents.\n- Intended as a management overview for the demo, not a formal driver safety, HR or disciplinary score.\n\n### Fleet and trip management
- Driver register with employee IDs, contact numbers and active/inactive status.
- Vehicle register with registration, make, model and default driver.
- Manual trip records and GPS trip tracking with driver and vehicle allocation.
- GPS route points stored locally. GPS distance is an estimate and depends on device reception.
- Unsafe vehicles are blocked from new manual trips, GPS trips and delivery dispatch until a later inspection marks them safe.

### Fuel and vehicle efficiency
- Fuel entries linked to a vehicle with mandatory odometer reading.
- Full-tank and partial-fill classification.
- Full-to-full fuel consumption calculation, including partial fills between full-tank readings.
- L/100 km and fuel cost per kilometre reporting.
- Odometer decreases break the calculation interval instead of creating negative distances.

### Safety and maintenance
- Pre-trip / post-trip checklist covering tyres, brakes, lights, mirrors, fluids, seatbelts, horn/wipers and body/safety equipment.
- Defect and unsafe-to-operate records. A vehicle marked unsafe is shown as off-road and blocked from new trips and delivery dispatch until a later safe inspection is recorded.
- Maintenance and repair history with odometer, work type, supplier, cost and next service date / odometer.
- Maintenance due and overdue indicators based on the latest recorded odometer and service schedule.

### Tyre and wheel management
- Vehicle-linked tyre register with position, brand, size, serial / DOT reference, fitment date, odometer, tread depth, status, cost and notes.
- Track tyres through in-service, rotation, repair, retread, removal and scrapping states.
- CSV export and JSON backup / restore support. This is an operational tracking concept, not a tyre safety or legal compliance certification.

### Compliance document register
- Vehicle and driver document expiry tracking.
- Suggested document types include licence disc, insurance, roadworthy certificate, operating permit, driver licence and Professional Driving Permit (PrDP).
- Expired and due-within-30-days reminders in the app.
- This is a reminder register only. It does not determine which permits or certificates are legally required for a particular vehicle, driver or operation.

### Logistics operations
- Dispatch and delivery register with unique job / waybill reference, customer, driver, vehicle, collection and destination.
- Load description, package quantity, weight, consignor, consignee, receiver contact and loading instructions.
- Delivery status tracking, editable recipient and proof-of-delivery reference. Marking a job delivered prompts when no POD reference has been entered.
- Import separate BEFORE and AFTER photo evidence for manual trips, GPS trips, vehicle inspections and deliveries. Use BEFORE photos to record existing damage or collection condition, then AFTER photos to show the condition after the trip, repair or delivery. Up to 3 images per stage and 6 per record. JPG, PNG and WebP are resized to 1600 px and compressed to no more than 1 MB each; original files are limited to 10 MB each, with a 10 MB total image-storage cap per workspace. Attachments are stored locally in IndexedDB and included in JSON backups with their BEFORE/AFTER labels.
- Operating expense register for tolls, parking, cleaning, permits/admin, accommodation, allowances and other costs.
- Incident and breakdown register with severity, location, description and follow-up action.

### Reporting and backups
- Dashboard, date-filtered trip/fuel reports, fuel efficiency and per-vehicle operating cost per kilometre.
- Operating cost reports combine fuel, recorded maintenance and other recorded expenses.
- CSV exports for trips, fuel, inspections, maintenance, documents, expenses, incidents and deliveries.
- JSON backup and restore includes all operational records. Operations records can be deleted when entered in error; delivery recipient and POD details can be updated after delivery.
- Browser-local storage and service-worker caching for offline app loading.

## Publish with GitHub Pages
1. Open Settings → Pages.
2. Choose Deploy from a branch.
3. Select branch main and folder /(root), then Save.
4. Wait for the Pages deployment in Actions.
5. Site URL: https://mrnova7777.github.io/ZA-Reports-System/

## Data, privacy and limitations
- Records stay in this browser's local storage. There is no cloud sync, central database or real multi-device access.
- Demo usernames, passwords, roles and workspace separation are client-side only. This is not secure authentication or server-enforced tenant isolation.
- Export JSON backups regularly. Clearing browser data can erase records.
- Do not store sensitive personal information, identity documents, medical records or confidential customer data in this demo.
- GPS requires HTTPS and location permission. Keep the page open while tracking; device battery management may interrupt it.
- GPS distance can be inaccurate with poor reception. If a trip start time is entered in the past, elapsed time includes the earlier period, but GPS route points and distance are captured only after tracking starts.
- This version does not upload route coordinates or sync trip/POD attachments to a server. Images are stored locally in this browser only and included in exported JSON backups.
- The safety checklist is an internal operational record, not a statutory inspection or roadworthy certificate.
- The document register is a reminder tool, not legal advice or a compliance determination. Confirm requirements for each vehicle, driver, load and service with the relevant authority.

## Demo sign-in and fleet workspaces

| Role | Username | Password | Workspace access |
|---|---|---|---|
| Admin | `admin` | `Admin123!` | Main Fleet and Branch 2 |
| Fleet Manager | `manager` | `Manager123!` | Main Fleet |
| Driver | `driver` | `Driver123!` | Main Fleet |

The Admin can switch between the two demo workspaces. Each workspace stores its records separately in this browser. Existing records from the original `za-reports-v1` storage are migrated into Main Fleet. An active GPS trip must be ended before switching workspaces or signing out.

**Demo limitation:** credentials, roles and records are held client-side in browser storage. Do not reuse real passwords or treat the demo as a production multi-tenant fleet system.

## South African reference points

The register includes common operational records, but requirements depend on the vehicle class, load, route and type of service. Useful official starting points:

- [South African Government: Professional Driving Permit (PrDP)](https://www.gov.za/services/driving-licence/professional-driving-permit)
- [Department of Transport: Roadworthiness](https://www.transport.gov.za/?page_id=1185)
- [Department of Transport: National Land Transport Act and regulations](https://www.transport.gov.za/)

For example, the Government's PrDP guidance identifies categories of goods and passenger vehicles for which a PrDP is required, while the Department of Transport explains roadworthiness testing requirements. These rules are not universal to every vehicle in every fleet. Verify the current rules for your specific operation.


## v0.3.1 visual refresh
- Refined form fields, dropdowns, file inputs and focus states with a softer dark-slate treatment.
- Updated the main navigation tabs with a cleaner segmented style and improved horizontal scrolling on smaller screens.
- No application data model or feature behaviour changed.
