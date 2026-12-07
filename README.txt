PAWNA — Free PWA v1.0

WINDOWS PREVIEW: Extract ZIP, double-click index.html in Edge or Chrome. This is a local preview only.

IPHONE INSTALL (HTTPS):
1. Create a free GitHub account if needed. Create a public repository named pawna (only app source, NEVER upload personal backups).
2. Upload index.html, manifest.webmanifest, sw.js, icon-192.png and icon-512.png to repository root. Commit.
3. In repository Settings > Pages, choose Deploy from a branch, main, /(root), Save. Use the published HTTPS URL shown by GitHub Pages.
4. Open the URL in iPhone Safari. Share > Add to Home Screen > Add. Open the icon. After the first online load, the service worker caches the app for offline use.
5. Keep the same URL for continued access to the same local database. Export JSON backups regularly. Safari and installed web app storage may be separate; restore a backup if moving between them.

SMS: Copy transaction SMS to SMS tab. Review amount, person, type, date, method and reference before Save. No direct SMS access; no bank connection. Shortcuts may be configured to assist copying SMS, subject to iOS permissions. Do not include OTP or PIN. The parser is heuristic, not validated against all providers.

DATA: Local browser storage, not encrypted by this app; protect your device. No cloud sync or server. Backup JSON contains private data; store securely. Restore replaces existing records. CSV opens in Excel. Amounts stored as integer paisa. Separate gross receivable/payable per person; repayment cannot exceed aggregate outstanding. Dates are manually adjustable.

TESTING: Chromium smoke test for core ledger, persistence and SMS parser. Actual iPhone installation and offline behavior still need device testing.
