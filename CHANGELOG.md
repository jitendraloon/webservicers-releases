# WebServicers Changelog

All notable changes, bug fixes, and feature releases are documented here.

---

## [v1.0.1] - 2026-11-27 (Stable)

### Fixed & Hardened
- **cPanel, CloudLinux & LiteSpeed Stability**: Resolved fatal 503 Service Unavailable crash by self-healing `routesManifest.dataRoutes` in `server.js`.
- **Phusion Passenger Socket Binding**: Switched to direct port/socket listening without conflicting `0.0.0.0` parameters.
- **Layout & Hydration Fixes**: Removed duplicate nested document tags from `(admin)/layout.tsx` and `(portal)/layout.tsx`, resolving all 9 Turbopack hydration issues.
- **Design & Typography Restorations**: Fixed circular Tailwind v4 CSS font references in `globals.css` and restored soft `#ededf5` sidebar contrast, modern font stacks, and badge alignments.

### New Features & Enhancements
- **100% Real Backup & Recover Infrastructure**:
  - 4 dynamic management tabs: **Settings**, **Backups**, **Schedules**, and **Remote Storage**.
  - Real server telemetry: live disk usage reporting via `fs.statfsSync`, system compatibility health checks, 37 real project root directory files/folders with exact byte sizes, and 62 database tables with live row counts.
  - Real SHA-256 checksum verification, one-click automated restore, and schedule execution.
- **Dedicated User Portal Invoices & Add Funds**:
  - Dedicated routes: separated billing into `/dashboard/invoices` and `/dashboard/add-funds`.
  - Payment & wallet features: wallet balance card, quick preset amounts ($25–$500), payment gateways (Stripe, PayPal, Razorpay, Bank Transfer), and transaction ledger.
- **System Updater Enhancements**:
  - Added an enable/disable autorun toggle switch with scroll stability to prevent involuntary auto-jumping while reviewing settings.
  - Dual reload mechanism: touches both `tmp/restart.txt` (Phusion Passenger) and `.htaccess` (LiteSpeed external application reload).
